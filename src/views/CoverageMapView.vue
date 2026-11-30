<script setup lang="ts">
import { Icon } from '@iconify/vue/offline'
import { defineAsyncComponent } from 'vue'
import { useRouter } from 'vue-router'

defineOptions({ name: 'CoverageMapView' })

const router = useRouter()
const NodeCoverageMap = defineAsyncComponent(() => import('@/components/NodeCoverageMap.vue'))

function openVps(uuid: string) {
  if (uuid)
    void router.push({ name: 'instance-detail', params: { id: uuid } })
}
</script>

<template>
  <div class="coverage-page flex w-full flex-col gap-3 px-3 pb-3 pt-3 sm:px-5">
    <div class="flex flex-wrap items-center gap-3">
      <button
        type="button"
        class="inline-flex items-center gap-1.5 rounded-lg border border-border/60 bg-background/60 px-2.5 py-1.5 text-xs font-semibold text-foreground transition-colors hover:bg-background"
        @click="router.push({ name: 'home' })"
      >
        <Icon icon="tabler:arrow-left" width="15" height="15" />
        返回首页
      </button>
      <div class="min-w-0">
        <h1 class="m-0 truncate text-base font-semibold sm:text-lg">
          点亮地图
        </h1>
        <p class="m-0 mt-0.5 truncate text-[11px] text-muted-foreground sm:text-xs">
          按国家点亮的节点覆盖图 · 悬停看 VPS · 点击国家展开列表 · 点节点看详情
        </p>
      </div>
    </div>
    <div class="min-h-0 sm:h-[min(76dvh,52rem)] sm:min-h-[22rem]">
      <NodeCoverageMap @open-vps="openVps" />
    </div>
  </div>
</template>
