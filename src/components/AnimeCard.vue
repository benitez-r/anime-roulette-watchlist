<script setup>
import { computed, ref, watch } from 'vue'

const props = defineProps({
  anime: {
    type: Object,
    default: null,
  },
  loading: {
    type: Boolean,
    default: false,
  },
  error: {
    type: String,
    default: '',
  },
  inWatchlist: {
    type: Boolean,
    default: false,
  },
})

const emit = defineEmits(['add'])

const synopsisExpanded = ref(false)

const animeImage = computed(() => {
  return (
    props.anime?.images?.jpg?.large_image_url ||
    props.anime?.images?.jpg?.image_url ||
    props.anime?.images?.webp?.large_image_url ||
    props.anime?.images?.webp?.image_url ||
    ''
  )
})

const synopsis = computed(() => {
  return props.anime?.synopsis || 'No synopsis available yet.'
})

const needsTruncation = computed(() => synopsis.value.length > 240)

const visibleSynopsis = computed(() => {
  if (synopsisExpanded.value || !needsTruncation.value) {
    return synopsis.value
  }

  return `${synopsis.value.slice(0, 240)}...`
})

watch(
  () => props.anime?.mal_id,
  () => {
    synopsisExpanded.value = false
  },
)
</script>

<template>
  <section
    class="rounded-3xl border border-violet-400/20 bg-indigo-950/35 p-5 shadow-2xl shadow-purple-950/30 backdrop-blur-sm"
  >
    <div
      v-if="props.loading"
      class="space-y-4"
    >
      <div class="flex items-center gap-3 text-fuchsia-300">
        <div
          class="h-5 w-5 animate-spin rounded-full border-2 border-fuchsia-400 border-t-transparent"
        ></div>
        <p class="font-semibold tracking-wide">Shuffling anime reels...</p>
      </div>

      <div class="grid grid-cols-3 gap-2">
        <div class="h-3 animate-pulse rounded bg-violet-900/70"></div>
        <div class="h-3 animate-pulse rounded bg-violet-900/70"></div>
        <div class="h-3 animate-pulse rounded bg-violet-900/70"></div>
      </div>
      <div class="h-72 animate-pulse rounded-2xl bg-indigo-950/70"></div>
    </div>

    <div
      v-else-if="error"
      class="rounded-2xl border border-pink-400/40 bg-pink-500/10 p-4 text-pink-100"
    >
      <h3 class="text-lg font-semibold">Spin failed</h3>
      <p class="mt-2 text-sm text-pink-100/90">{{ error }}</p>
    </div>

    <div
      v-else-if="anime"
      class="space-y-4"
    >
      <div class="overflow-hidden rounded-2xl border border-violet-400/20 bg-indigo-950/50">
        <img
          v-if="animeImage"
          :src="animeImage"
          :alt="anime.title"
          class="h-80 w-full bg-black/20 object-contain"
          loading="lazy"
        />
        <div
          v-else
          class="flex h-80 items-center justify-center bg-indigo-950/40 text-violet-200"
        >
          No poster available
        </div>
      </div>

      <div>
        <h2 class="text-2xl font-black text-white">{{ anime.title }}</h2>
        <p class="mt-1 text-sm text-violet-200">
          Score: <span class="font-semibold text-fuchsia-300">{{ anime.score ?? 'N/A' }}</span> ·
          Episodes:
          <span class="font-semibold text-violet-300">{{ anime.episodes ?? 'Unknown' }}</span> ·
          Rating: <span class="font-semibold text-pink-300">{{ anime.rating || 'Unknown' }}</span>
        </p>
      </div>

      <div
        class="rounded-2xl border border-violet-400/20 bg-black/25 p-4 shadow-[0_0_25px_rgba(168,85,247,0.08)]"
      >
        <p class="text-sm leading-relaxed text-violet-100/90">
          {{ visibleSynopsis }}
          <button
            v-if="needsTruncation"
            type="button"
            class="ml-2 font-semibold text-fuchsia-300 underline-offset-4 hover:text-fuchsia-200 hover:underline"
            @click="synopsisExpanded = !synopsisExpanded"
          >
            {{ synopsisExpanded ? 'Show less' : 'Read more' }}
          </button>
        </p>
      </div>

      <div class="flex flex-wrap gap-3">
        <button
          type="button"
          class="rounded-full border border-fuchsia-300/50 bg-violet-500/20 px-4 py-2 text-sm font-semibold text-fuchsia-100 transition hover:bg-violet-500/30 disabled:cursor-not-allowed disabled:opacity-50"
          :disabled="inWatchlist"
          @click="emit('add', anime)"
        >
          {{ inWatchlist ? 'In Watchlist' : 'Add to Watchlist' }}
        </button>

        <a
          :href="anime.url"
          target="_blank"
          rel="noopener noreferrer"
          class="rounded-full border border-violet-300/20 px-4 py-2 text-sm font-semibold text-violet-100 transition hover:border-fuchsia-300/40 hover:text-white"
        >
          Open on MAL
        </a>
      </div>
    </div>

    <div
      v-else
      class="rounded-2xl border border-violet-400/20 bg-indigo-950/35 p-6 text-center text-violet-200"
    >
      Pull the lever to request your first random anime.
    </div>
  </section>
</template>
