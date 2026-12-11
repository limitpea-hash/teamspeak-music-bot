<template>
  <div class="playlist-page">
    <button class="back-btn" @click="$router.back()">
      <Icon icon="mdi:arrow-left" />
      返回
    </button>
    <div v-if="loading" class="loading">加载中...</div>

    <div v-else-if="!botId" class="loading">请先选择一个机器人，再打开{{ kind === 'album' ? '专辑' : '歌单' }}。</div>

    <template v-else-if="playlist">
      <!-- Hero Header -->
      <div class="playlist-hero">
        <CoverArt :url="playlist.coverUrl" :size="200" :radius="14" :show-shadow="true" />
        <div class="playlist-meta">
          <h1 class="playlist-title">{{ playlist.name }}</h1>
          <p class="playlist-desc" v-if="playlist.description">{{ playlist.description }}</p>
          <div class="playlist-stats">
            {{ songs.length }} 首歌曲
          </div>
          <div class="playlist-actions">
            <button v-if="canPlayAll" class="play-all-btn" @click="playAll">
              <Icon icon="mdi:play" />
              播放全部
            </button>
            <button
              v-if="kind === 'playlist'"
              class="fav-btn"
              :class="{ favorited }"
              @click="toggleFavorite"
            >
              <Icon :icon="favorited ? 'mdi:heart' : 'mdi:heart-outline'" />
              {{ favorited ? '已收藏' : '收藏' }}
            </button>
          </div>
        </div>
      </div>

      <!-- Song List -->
      <div class="song-list">
        <SongCard
          v-for="(song, i) in songs"
          :key="song.id"
          :song="song"
          :index="i + 1"
          :active="store.currentSong?.id === song.id"
          @play="store.playSong(song)"
          @playNext="store.playNextSong(song)"
          @add="store.addSong(song)"
        />
      </div>
    </template>

    <div v-else class="loading">{{ kind === 'album' ? '专辑' : '歌单' }}不存在或加载失败</div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted, watch } from 'vue';
import { useRoute } from 'vue-router';
import { Icon } from '@iconify/vue';
import axios from 'axios';
import { usePlayerStore } from '../stores/player.js';
import { useSession } from '../composables/useSession.js';
import CoverArt from '../components/CoverArt.vue';
import SongCard from '../components/SongCard.vue';

const store = usePlayerStore();
const route = useRoute();
const { can, guestCan } = useSession();

// "Play all" loads + plays the whole collection (clears the queue). Members
// need player.control; guests need the playCollection flag (issue #103).
const canPlayAll = computed(() => can('player.control') || guestCan('playCollection'));

import { Song } from '../stores/player.js';

interface PlaylistDetail {
  id: string;
  name: string;
  description: string;
  coverUrl: string;
  songCount: number;
}

const kind = computed(() => route.meta.kind === 'album' ? 'album' : 'playlist');
const collectionId = computed(() => typeof route.params.id === 'string' ? route.params.id : '');
const collectionPlatform = computed(() => typeof route.query.platform === 'string' ? route.query.platform : 'netease');
const botId = computed(() => store.bots.find((bot) => bot.id === store.activeBotId)?.id);
const loadingBots = ref(!botId.value);

const playlist = ref<PlaylistDetail | null>(null);
const songs = ref<Song[]>([]);
const loading = ref(true);
const favorited = ref(false);

async function playAll() {
  if (!botId.value) return;
  const id = collectionId.value;
  const platform = collectionPlatform.value;
  if (kind.value === 'album') {
    await store.playAlbum(id, platform);
  } else {
    await store.playPlaylist(id, platform);
  }
}

onMounted(async () => {
  if (!loadingBots.value) return;
  try { await store.fetchBots(); } catch { /* show the no-bot state */ }
  finally { loadingBots.value = false; }
});

watch([collectionId, collectionPlatform, kind, botId, loadingBots],
  async ([id, platform, collectionKind, selectedBotId, pendingBots], _previous, onCleanup) => {
  const request = new AbortController();
  onCleanup(() => request.abort());
  playlist.value = null;
  songs.value = [];
  favorited.value = false;
  loading.value = pendingBots || Boolean(selectedBotId && id);
  if (pendingBots || !selectedBotId || !id) return;

  const root = collectionKind === 'album' ? 'album' : 'playlist';
  const url = `/api/music/${root}/${encodeURIComponent(id)}`;
  const options = { params: { platform, botId: selectedBotId }, signal: request.signal };
  // Albums have no separate detail endpoint; tracks supply their display title.
  const [detailRes, songsRes] = await Promise.allSettled([
    collectionKind === 'playlist' ? axios.get(`${url}/detail`, options) : Promise.resolve(null),
    axios.get(url, options),
  ]);
  if (request.signal.aborted) return;

  const detail = detailRes.status === 'fulfilled' ? detailRes.value?.data?.playlist : null;
  const songList = songsRes.status === 'fulfilled' ? (songsRes.value.data?.songs ?? []) : [];

  if (detail) {
    playlist.value = detail;
  } else if (songList.length > 0) {
    // Fall back to a stub built from the route + first song. For albums,
    // every song's `album` field carries the real album name.
    const fallbackName = collectionKind === 'album'
      ? (songList[0]?.album || '专辑')
      : '歌单';
    playlist.value = {
      id,
      name: fallbackName,
      description: '',
      coverUrl: songList[0]?.coverUrl ?? '',
      songCount: songList.length,
    };
  } else {
    playlist.value = null;
    if (detailRes.status === 'rejected') {
      console.error('Failed to load detail:', (detailRes.reason as any)?.response?.status, (detailRes.reason as any)?.message);
    }
  }
  songs.value = songList;

  // Check favorite status after songs are resolved
  if (collectionKind === 'playlist') {
    favorited.value = store.isFavorited(id, platform);
  }

  loading.value = false;
}, { immediate: true });

async function toggleFavorite() {
  const id = route.params.id as string;
  const platform = (route.query.platform as string) || 'netease';
  if (favorited.value) {
    const fav = store.favoritedPlaylists.find((f) => f.playlistId === id && f.platform === platform);
    if (fav) {
      await store.removeFavorite(fav.id);
      favorited.value = false;
    }
  } else {
    await store.addFavorite({
      platform,
      playlistId: id,
      name: playlist.value?.name ?? '未知歌单',
      coverUrl: playlist.value?.coverUrl ?? '',
      songCount: songs.value.length,
    });
    favorited.value = true;
  }
}
</script>

<style lang="scss" scoped>
.back-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  font-size: 14px;
  opacity: 0.7;
  margin-bottom: 16px;
  transition: opacity var(--transition-fast);
  &:hover { opacity: 1; }
}

.playlist-hero {
  display: flex;
  gap: 32px;
  margin-bottom: 36px;
}

.playlist-meta {
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.playlist-title {
  font-size: 28px;
  font-weight: 800;
  margin-bottom: 8px;
}

.playlist-desc {
  font-size: 13px;
  color: var(--text-secondary);
  margin-bottom: 8px;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.playlist-stats {
  font-size: 12px;
  color: var(--text-tertiary);
  margin-bottom: 16px;
}

.play-all-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 28px;
  background: var(--color-primary);
  color: white;
  border-radius: var(--radius-lg);
  font-size: 14px;
  font-weight: 600;
  width: fit-content;
  transition: transform var(--transition-fast);

  &:hover { transform: scale(1.04); }
  &:active { transform: scale(0.96); }
}

.playlist-actions {
  display: flex;
  align-items: center;
  gap: 12px;
}

.fav-btn {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 10px 20px;
  background: transparent;
  color: var(--text-secondary);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-lg);
  font-size: 14px;
  font-weight: 500;
  transition: all var(--transition-fast);
  cursor: pointer;

  &:hover {
    color: var(--color-primary);
    border-color: var(--color-primary);
    background: var(--color-primary-8);
  }

  &.favorited {
    color: #e74c3c;
    border-color: #e74c3c;
    background: rgba(231, 76, 60, 0.08);

    &:hover {
      background: rgba(231, 76, 60, 0.15);
    }
  }
}

.song-list {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.loading {
  text-align: center;
  padding: 60px;
  color: var(--text-secondary);
}
</style>
