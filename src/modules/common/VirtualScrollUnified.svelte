<script>
  import { onMount, untrack } from 'svelte';

  let {
    items = [],
    getKey = null,
    filter = null,
    filterKey = 0,
    debounceMs = 50,
    overscan = 5,
    estimatedHeight = 30,
    height = '100%',
    start = $bindable(0),
    end = $bindable(Math.min(items.length, 50)),
    children,
  } = $props();

  // Height cache - keyed by item identity if getKey provided, otherwise by index
  // Using plain Map intentionally - we don't want reactivity here
  // eslint-disable-next-line svelte/prefer-svelte-reactivity
  const heightCache = new Map();

  let viewport = $state();
  let viewportHeight = $state(0);
  let mounted = $state(false);
  let totalHeight = $state(0);
  let offsetCache = $state([]);

  // Active items (filtered or raw) - initialize from items, effect will filter if needed
  // svelte-ignore state_referenced_locally
  let activeItems = $state(items);
  let filterTimer = null;
  let recalcScheduled = false;
  let isScrolling = false;
  let scrollTimer;
  let prevItemsLength = items.length;

  // Apply filter with debounce, or use items directly
  $effect(() => {
    if (filter) {
      // Capture reactive dependencies
      const currentItems = items;
      const currentFilter = filter;
      void filterKey;

      clearTimeout(filterTimer);
      filterTimer = setTimeout(() => {
        activeItems = currentItems.filter(currentFilter);
      }, debounceMs);

      return () => clearTimeout(filterTimer);
    } else {
      // No filter - use items directly
      activeItems = items;
    }
  });

  // Visible items slice
  const visibleItems = $derived(
    activeItems.slice(start, end).map((item, i) => ({
      index: i + start,
      item,
      key: getKey ? getKey(item) : i + start,
    })),
  );

  const topPadding = $derived(start > 0 ? offsetCache[start] || 0 : 0);

  function measureHeight(node, { key, index }) {
    // Measure once on mount
    const height = node.offsetHeight;
    if (height > 0) {
      updateHeight(key, index, height);
    }
  }

  function updateHeight(key, index, height) {
    const cacheKey = getKey ? key : index;
    if (!heightCache.has(cacheKey)) {
      heightCache.set(cacheKey, height);
      if (!isScrolling) {
        scheduleRecalc();
      }
    }
  }

  function getEstimatedHeight() {
    if (heightCache.size === 0) return estimatedHeight;
    let total = 0;
    for (const h of heightCache.values()) {
      total += h;
    }
    return total / heightCache.size;
  }

  function scheduleRecalc() {
    if (recalcScheduled) return;
    recalcScheduled = true;
    requestAnimationFrame(() => {
      recalcScheduled = false;
      recalculateOffsets();
      // Update visible range with actual measured heights
      if (viewport && viewportHeight > 0 && activeItems.length > 0) {
        updateVisibleRange(viewport.scrollTop);
      }
    });
  }

  function recalculateOffsets() {
    untrack(() => {
      if (!activeItems.length) {
        offsetCache = [];
        totalHeight = 0;
        return;
      }

      const avgHeight = getEstimatedHeight();
      const newOffsets = [];
      let offset = 0;

      for (let i = 0; i < activeItems.length; i++) {
        newOffsets[i] = offset;
        const cacheKey = getKey ? getKey(activeItems[i]) : i;
        const height = heightCache.get(cacheKey) || avgHeight;
        offset += height;
      }

      offsetCache = newOffsets;
      totalHeight = offset;
    });
  }

  function getHeightForIndex(index) {
    const avg = getEstimatedHeight();
    if (index < 0 || index >= activeItems.length) return avg;
    const cacheKey = getKey ? getKey(activeItems[index]) : index;
    return heightCache.get(cacheKey) || avg;
  }

  function findStartIndex(scrollTop) {
    if (!activeItems.length || !offsetCache.length) return 0;

    let left = 0;
    let right = activeItems.length - 1;

    while (left < right) {
      const mid = Math.floor((left + right) / 2);
      const offset = offsetCache[mid];
      const height = getHeightForIndex(mid);

      if (offset + height > scrollTop) {
        right = mid;
      } else {
        left = mid + 1;
      }
    }

    return Math.max(0, left - overscan);
  }

  function findEndIndex(startIdx, scrollTop) {
    if (!activeItems.length) return 0;

    const viewportBottom = scrollTop + viewportHeight;

    for (let i = startIdx; i < activeItems.length; i++) {
      const offset = offsetCache[i] || 0;
      if (offset > viewportBottom) {
        return Math.min(activeItems.length, i + overscan);
      }
    }

    return activeItems.length;
  }

  function updateVisibleRange(scrollTop) {
    const newStart = findStartIndex(scrollTop);
    const newEnd = findEndIndex(newStart, scrollTop);

    if (start !== newStart || end !== newEnd) {
      start = newStart;
      end = newEnd;
    }
  }

  function handleScroll() {
    if (!mounted) return;

    isScrolling = true;
    clearTimeout(scrollTimer);
    scrollTimer = setTimeout(() => {
      isScrolling = false;
    }, 150);

    updateVisibleRange(viewport.scrollTop);
  }

  export function scrollToIndex(index, opts = {}) {
    if (!mounted || index < 0 || index >= activeItems.length) return;

    const targetOffset = offsetCache[index] || index * getEstimatedHeight();
    viewport.scrollTo({
      top: targetOffset,
      behavior: 'smooth',
      ...opts,
    });
  }

  onMount(() => {
    mounted = true;
    // Defer initial range calculation to next frame when viewport is measured
    requestAnimationFrame(() => {
      if (viewportHeight > 0 && activeItems.length > 0) {
        updateVisibleRange(viewport?.scrollTop || 0);
      }
    });
  });

  // When active items change, recalculate offsets and reset view
  $effect(() => {
    const len = activeItems.length;
    if (len > 0) {
      untrack(() => {
        // Reset height cache if using index-based caching AND items actually changed
        if (!getKey && len !== prevItemsLength) {
          heightCache.clear();
        }
        prevItemsLength = len;
        recalculateOffsets();
        // Only reset scroll position after mount
        if (mounted && viewport) {
          viewport.scrollTop = 0;
        }
        start = 0;
        // Set initial end based on viewport
        const estHeight = getEstimatedHeight();
        const visibleCount = viewportHeight > 0
          ? Math.ceil(viewportHeight / estHeight) + overscan * 2
          : 50;
        end = Math.min(len, visibleCount);
      });
    }
  });

  // When viewport height changes, update visible range
  $effect(() => {
    if (viewportHeight > 0 && mounted && activeItems.length > 0) {
      untrack(() => {
        updateVisibleRange(viewport?.scrollTop || 0);
      });
    }
  });
</script>

<virtual-scroll-viewport
  bind:this={viewport}
  bind:offsetHeight={viewportHeight}
  onscroll={handleScroll}
  style="height: {height};"
>
  <virtual-scroll-content style="height: {totalHeight}px;">
    <virtual-scroll-items style="transform: translateY({topPadding}px);">
      {#each visibleItems as { index, item, key } (key)}
        <virtual-scroll-item use:measureHeight={{ key, index }}>
          {#if children}
            {@render children({ item, index })}
          {:else}
            <div>Item {index}</div>
          {/if}
        </virtual-scroll-item>
      {/each}
    </virtual-scroll-items>
  </virtual-scroll-content>
</virtual-scroll-viewport>

<style>
  virtual-scroll-viewport {
    display: block;
    position: relative;
    overflow-y: auto;
    overflow-x: hidden;
    overflow-anchor: none;
    -webkit-overflow-scrolling: touch;
    width: 100%;
  }

  virtual-scroll-content {
    display: block;
    position: relative;
    min-width: 100%;
  }

  virtual-scroll-items {
    display: block;
    will-change: transform;
  }

  virtual-scroll-item {
    display: block;
    contain: layout style paint;
  }
</style>
