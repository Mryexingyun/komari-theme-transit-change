<script setup lang="ts">
import type { NodeData } from '@/stores/nodes'
import { Icon } from '@iconify/vue/offline'
import { computed, onMounted, ref } from 'vue'
import { useNodeGeoClusters } from '@/composables/useNodeGeoClusters'
import { useAppStore } from '@/stores/app'
import { getCountryCodeFromRegion } from '@/utils/geoHelper'

const props = defineProps<{
  nodes?: NodeData[]
}>()

const emit = defineEmits<{
  /** 下拉列表里点了某台 VPS：交给上层路由跳详情页。 */
  openVps: [uuid: string]
}>()

/**
 * 点亮地图：夜景底图 + 按国家整片点亮的轮廓。
 *
 * 轮廓是构建期从 world-atlas countries-50m 预投影、简化过的静态 JSON
 * （`public/images/world/countries.paths.json`，等距矩形 74°N ~ 50°S，126 KB），
 * 运行时零地理库依赖；哪些国家点亮由 `useNodeGeoClusters` 的区域代码决定。
 *
 * 交互：悬停看简要 VPS 名字，点击国家展开该国家的 VPS 下拉列表，
 * 列表里点某台 VPS 才跳详情页。布局按「组件自身宽度」做容器查询适配。
 */

const WORLD_PATHS_URLS = [
  '/images/world/countries.paths.json',
  `${import.meta.env.BASE_URL}images/world/countries.paths.json`,
]
const MAP_WIDTH = 1440
const MAP_HEIGHT = 720
const NORTH = 74
const SOUTH = -50
const EARTH_NIGHT_TEXTURE = '/images/earth/earth-night.jpg'
const SCAN_DURATION_MS = 1400
const TOOLTIP_WIDTH = 232
const TOOLTIP_HEIGHT = 176

/** 地区代码 → 国家代码：港澳并进中国，让整个中国轮廓一起亮。 */
const REGION_COUNTRY_ALIAS: Record<string, string> = {
  HK: 'CN',
  MO: 'CN',
}

const LEGEND_FILTERS = [
  { key: 'all', label: '全部' },
  { key: 'online', label: '在线' },
  { key: 'offline', label: '离线' },
] as const

interface RegionNode {
  uuid: string
  name: string
  online: boolean
  group: string
}

interface LitRegion {
  id: string
  code: string
  countryCode: string
  label: string
  servers: number
  onlineServers: number
  offlineServers: number
  rate: number
  x: number
  y: number
  lat: number
  uuid: string
}

interface LitCountry {
  code: string
  d: string
  servers: number
  onlineServers: number
  color: string
  edge: string
  halo: string
  scanDelayMs: number
  regionIds: string
}

interface WorldPaths {
  width: number
  height: number
  north: number
  south: number
  countries: Record<string, string>
}

const appStore = useAppStore()
const { displayNodes, regionClusters, totalServers, onlineServers, offlineServers } = useNodeGeoClusters({ nodes: () => props.nodes })

const hoveredId = ref('')
const hoveredCountryCode = ref('')
const pinnedId = ref('')
const expandedCountryCode = ref('')
const world = ref<WorldPaths | null>(null)
const loadFailed = ref(false)
const canHover = ref(true)
const legendCollapsed = ref(false)
const legendFilter = ref<'all' | 'online' | 'offline'>('all')
const mapHost = ref<HTMLElement | null>(null)
const pointer = ref({ x: 16, y: 16 })

onMounted(async () => {
  canHover.value = window.matchMedia('(hover: hover) and (pointer: fine)').matches
  for (const url of [...new Set(WORLD_PATHS_URLS)]) {
    try {
      const response = await fetch(url)
      if (!response.ok)
        continue
      world.value = await response.json() as WorldPaths
      return
    }
    catch {
      // 换下一个候选地址；都失败才标记降级。
    }
  }
  loadFailed.value = true
})

const onlineRate = computed(() => {
  if (totalServers.value === 0)
    return 0
  return Math.round((onlineServers.value / totalServers.value) * 100)
})

const coverageRate = computed(() => {
  const continents = new Set<string>()
  for (const cluster of regionClusters.value) {
    const [lat, lng] = cluster.coord
    if (lat >= 12)
      continents.add(lng < -30 ? 'na' : lng > 60 ? 'as' : 'eu')
    else if (lat <= -10)
      continents.add('sa')
    else
      continents.add(lng > 40 ? 'af' : 'sa')
  }
  return Math.round((continents.size / 6) * 100)
})

function project(coord: [number, number]) {
  const [lat, lng] = coord
  return {
    x: ((lng + 180) / 360) * MAP_WIDTH,
    y: ((NORTH - lat) / (NORTH - SOUTH)) * MAP_HEIGHT,
  }
}

/** 按国家聚合节点，hover / 下拉列表 / 跳转都从这里取名字和 UUID。 */
const nodesByCountry = computed(() => {
  const map = new Map<string, RegionNode[]>()
  for (const node of displayNodes.value) {
    const raw = (getCountryCodeFromRegion(node.region) || node.region?.trim().toUpperCase() || '')
    if (!raw)
      continue
    const country = REGION_COUNTRY_ALIAS[raw] ?? raw
    const list = map.get(country) ?? []
    list.push({
      uuid: node.uuid,
      name: node.name,
      online: node.online === true,
      group: node.group ?? '',
    })
    map.set(country, list)
  }
  return map
})

const litRegions = computed<LitRegion[]>(() => regionClusters.value.map((cluster) => {
  const point = project(cluster.coord)
  const offline = cluster.servers - cluster.onlineServers
  const rawCode = cluster.code.toUpperCase()
  const countryCode = REGION_COUNTRY_ALIAS[rawCode] ?? rawCode
  const nodes = nodesByCountry.value.get(countryCode) ?? []
  return {
    id: cluster.id,
    code: rawCode,
    countryCode,
    label: cluster.label || cluster.code,
    servers: cluster.servers,
    onlineServers: cluster.onlineServers,
    offlineServers: offline,
    rate: cluster.servers > 0 ? cluster.onlineServers / cluster.servers : 0,
    x: point.x,
    y: point.y,
    lat: cluster.coord[0],
    uuid: nodes[0]?.uuid ?? '',
  }
}))

/**
 * 在线率 → 颜色：100% 深青，掉一台转琥珀，全离线转玫红。
 * 色相沿青(187) → 琥珀(45) → 玫红(350) 连续插值，不给离散三档。
 */
function ratePalette(rate: number) {
  let hue: number
  if (rate >= 0.999)
    hue = 187
  else if (rate > 0.5)
    hue = 45 + (187 - 45) * ((rate - 0.5) / 0.5)
  else
    hue = 350 + (45 - 350) * rate * 2
  const safeHue = Math.round((hue + 360) % 360)
  return {
    color: `hsl(${safeHue} 82% 58%)`,
    edge: `hsl(${safeHue} 92% 74%)`,
    halo: `hsl(${safeHue} 90% 60%)`,
  }
}

/** 国家 → 聚合后的点亮片（同国多个地区合并成一片）。 */
const litCountries = computed<LitCountry[]>(() => {
  const paths = world.value?.countries
  if (!paths)
    return []
  const byCountry = new Map<string, { servers: number, online: number, latSum: number, count: number, regionIds: string[] }>()
  for (const region of litRegions.value) {
    const entry = byCountry.get(region.countryCode) ?? { servers: 0, online: 0, latSum: 0, count: 0, regionIds: [] }
    entry.servers += region.servers
    entry.online += region.onlineServers
    entry.latSum += region.lat
    entry.count += 1
    entry.regionIds.push(region.id)
    byCountry.set(region.countryCode, entry)
  }

  const result: LitCountry[] = []
  for (const [code, entry] of byCountry) {
    const d = paths[code]
    if (!d)
      continue
    const rate = entry.servers > 0 ? entry.online / entry.servers : 0
    const palette = ratePalette(rate)
    const centerLat = entry.latSum / Math.max(1, entry.count)
    result.push({
      code,
      d,
      servers: entry.servers,
      onlineServers: entry.online,
      color: palette.color,
      edge: palette.edge,
      halo: palette.halo,
      scanDelayMs: Math.round((Math.abs(centerLat) / 90) * SCAN_DURATION_MS),
      regionIds: entry.regionIds.join(','),
    })
  }
  return result.sort((a, b) => a.scanDelayMs - b.scanDelayMs)
})

/** 有独立轮廓的国家（50m 下港澳新都有，剩下的极小地区才走圆片）。 */
const fallbackRegions = computed(() => {
  const paths = world.value?.countries
  if (!paths)
    return litRegions.value
  return litRegions.value.filter(region => !paths[region.countryCode])
})

const baseShapes = computed(() => {
  const paths = world.value?.countries
  if (!paths)
    return []
  const lit = new Set(litCountries.value.map(item => item.code))
  return Object.entries(paths)
    .filter(([code]) => !lit.has(code))
    .map(([code, d]) => ({ code, d }))
})

const activeRegion = computed(() => {
  const id = pinnedId.value || hoveredId.value
  if (!id)
    return null
  return litRegions.value.find(region => region.id === id) ?? null
})

/** 东亚一带区域挨得近，标签按 x 排序做纵向避让，避免叠成一团。 */
const labelPositions = computed(() => {
  const sorted = [...litRegions.value].sort((a, b) => a.x - b.x || a.y - b.y)
  const accepted: Array<{ x: number, y: number }> = []
  const result = new Map<string, number>()
  for (const region of sorted) {
    let y = region.y - 18
    for (let guard = 0; guard < 6; guard++) {
      const collides = accepted.some(item => Math.abs(item.x - region.x) < 84 && Math.abs(item.y - y) < 15)
      if (!collides)
        break
      y -= 15
    }
    accepted.push({ x: region.x, y })
    result.set(region.id, y)
  }
  return result
})

const legendRegions = computed(() => litRegions.value.filter((region) => {
  if (legendFilter.value === 'online')
    return region.offlineServers === 0
  if (legendFilter.value === 'offline')
    return region.onlineServers === 0
  return true
}))

/** 跟随鼠标的浮层：显示该地区下每台 VPS 的名字与在线状态。 */
const tooltipVisible = computed(() => canHover.value && hoveredCountryCode.value !== '' && !expandedCountryCode.value)
const tooltipTitle = computed(() => litRegions.value.filter(region => region.countryCode === hoveredCountryCode.value).map(region => region.label).join(' / ') || hoveredCountryCode.value)
const tooltipNodes = computed(() => nodesByCountry.value.get(hoveredCountryCode.value) ?? [])
const tooltipOnline = computed(() => tooltipNodes.value.filter(node => node.online).length)

/** 点击国家后展开的下拉列表：一台 VPS 一行，点行跳详情。 */
const expandedCountry = computed(() => {
  const code = expandedCountryCode.value
  if (!code)
    return null
  const nodes = nodesByCountry.value.get(code) ?? []
  const regions = litRegions.value.filter(region => region.countryCode === code)
  const online = nodes.filter(node => node.online).length
  return {
    code,
    title: regions.map(region => region.label).join(' / ') || code,
    nodes,
    online,
    offline: nodes.length - online,
  }
})

function updatePointer(event: MouseEvent) {
  const host = mapHost.value
  if (!host)
    return
  const rect = host.getBoundingClientRect()
  pointer.value = {
    x: Math.max(8, Math.min(event.clientX - rect.left + 14, rect.width - TOOLTIP_WIDTH - 8)),
    y: Math.max(8, Math.min(event.clientY - rect.top + 14, rect.height - TOOLTIP_HEIGHT - 8)),
  }
}

function enterCountry(code: string, event: MouseEvent) {
  hoveredCountryCode.value = code
  updatePointer(event)
}

function moveTooltip(event: MouseEvent) {
  if (hoveredCountryCode.value)
    updatePointer(event)
}

function leaveTooltip() {
  hoveredCountryCode.value = ''
}

function enterRegion(region: LitRegion) {
  hoveredId.value = region.id
}

function leaveRegion() {
  hoveredId.value = ''
}

/** 单击国家 / 地区 / 侧栏项：展开该国家的 VPS 下拉列表（再点一次收起）。 */
function expandCountry(code: string) {
  expandedCountryCode.value = expandedCountryCode.value === code ? '' : code
  const first = litRegions.value.find(region => region.countryCode === code)
  pinnedId.value = expandedCountryCode.value ? (first?.id ?? '') : ''
  hoveredCountryCode.value = ''
}

function expandRegion(region: LitRegion) {
  expandCountry(region.countryCode)
}

function closeDropdown() {
  expandedCountryCode.value = ''
  pinnedId.value = ''
}

function openVps(uuid: string) {
  if (uuid)
    emit('openVps', uuid)
}

function firstRegionOf(country: LitCountry) {
  const ids = country.regionIds.split(',')
  return litRegions.value.find(region => ids.includes(region.id)) ?? null
}

function activateCountry(country: LitCountry) {
  const region = firstRegionOf(country)
  if (region)
    expandCountry(country.code)
}

function regionLabelForCountry(country: LitCountry) {
  return country.regionIds
    .split(',')
    .map(id => litRegions.value.find(region => region.id === id)?.label ?? '')
    .filter(Boolean)
    .join(' / ')
}

function legendNodeNames(region: LitRegion) {
  const nodes = nodesByCountry.value.get(region.countryCode) ?? []
  return nodes.map(node => node.name).join('、') || region.label
}
</script>

<template>
  <div class="coverage-map relative flex h-full min-h-0 w-full flex-col overflow-hidden rounded-2xl border border-white/25 bg-slate-950/80 shadow-[0_24px_80px_rgb(2_6_23/0.45)]">
    <div class="flex min-h-0 flex-1 flex-col">
      <div class="flex min-h-0 flex-1">
        <div ref="mapHost" class="map-host relative min-w-0 flex-1">
          <svg
            class="size-full"
            :viewBox="`0 0 ${MAP_WIDTH} ${MAP_HEIGHT}`"
            preserveAspectRatio="xMidYMid slice"
            role="img"
            aria-label="按国家点亮的节点覆盖地图"
          >
            <defs>
              <linearGradient id="lit-sheen" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#ffffff" stop-opacity="0.3" />
                <stop offset="55%" stop-color="#ffffff" stop-opacity="0.05" />
                <stop offset="100%" stop-color="#000000" stop-opacity="0.16" />
              </linearGradient>
              <linearGradient id="coverage-vignette" x1="0" y1="0" x2="0" y2="1">
                <stop offset="0%" stop-color="#020617" stop-opacity="0.36" />
                <stop offset="50%" stop-color="#020617" stop-opacity="0.1" />
                <stop offset="100%" stop-color="#020617" stop-opacity="0.55" />
              </linearGradient>
              <filter id="lit-glow" x="-30%" y="-30%" width="160%" height="160%">
                <feGaussianBlur stdDeviation="6" result="blur" />
                <feMerge>
                  <feMergeNode in="blur" />
                  <feMergeNode in="SourceGraphic" />
                </feMerge>
              </filter>
              <filter id="lit-halo" x="-40%" y="-40%" width="180%" height="180%">
                <feGaussianBlur stdDeviation="9" />
              </filter>
            </defs>

            <image
              :href="EARTH_NIGHT_TEXTURE"
              x="0"
              y="0"
              :width="MAP_WIDTH"
              :height="MAP_HEIGHT"
              preserveAspectRatio="none"
              class="coverage-texture"
            />
            <rect :width="MAP_WIDTH" :height="MAP_HEIGHT" fill="url(#coverage-vignette)" />
            <g class="coverage-grid">
              <line v-for="lng in 11" :key="`m-${lng}`" :x1="(lng - 1) * 144" y1="0" :x2="(lng - 1) * 144" :y2="MAP_HEIGHT" />
              <line v-for="lat in 7" :key="`p-${lat}`" x1="0" :y1="(lat - 1) * 120" :x2="MAP_WIDTH" :y2="(lat - 1) * 120" />
            </g>

            <g class="coverage-base">
              <path v-for="shape in baseShapes" :key="`base-${shape.code}`" :d="shape.d" />
            </g>

            <!-- 点亮国家：整片填充 + 外发光，打开时从赤道向两极依次扫亮 -->
            <g
              v-for="country in litCountries"
              :key="`lit-${country.code}`"
              class="coverage-shape"
              :class="[activeRegion && country.regionIds.split(',').includes(activeRegion.id) && 'is-active', hoveredCountryCode === country.code && 'is-hovered', expandedCountryCode === country.code && 'is-expanded']"
              :style="{
                '--lit-color': country.color,
                '--lit-edge': country.edge,
                '--lit-halo': country.halo,
                '--scan-delay': `${country.scanDelayMs}ms`,
              }"
              role="button"
              tabindex="0"
              :aria-label="`${regionLabelForCountry(country)}：${country.onlineServers} 在线，${country.servers - country.onlineServers} 离线，点击展开 VPS 列表`"
              @mouseenter="enterCountry(country.code, $event)"
              @mousemove="moveTooltip"
              @mouseleave="leaveTooltip"
              @click="activateCountry(country)"
              @keydown.enter.prevent="activateCountry(country)"
            >
              <path :d="country.d" class="shape-halo" filter="url(#lit-halo)" />
              <path :d="country.d" class="shape-fill" />
              <path :d="country.d" class="shape-sheen" />
              <path :d="country.d" class="shape-edge" filter="url(#lit-glow)" />
            </g>

            <!-- 极少数没有独立轮廓的地区：发光圆片兜底 -->
            <g
              v-for="region in fallbackRegions"
              :key="`dot-${region.id}`"
              class="coverage-shape is-dot"
              :class="[activeRegion?.id === region.id && 'is-active', expandedCountryCode === region.countryCode && 'is-expanded']"
              :style="{
                '--lit-color': ratePalette(region.rate).color,
                '--lit-edge': ratePalette(region.rate).edge,
                '--lit-halo': ratePalette(region.rate).halo,
                '--scan-delay': `${Math.round((Math.abs(region.lat) / 90) * SCAN_DURATION_MS)}ms`,
              }"
              role="button"
              tabindex="0"
              :aria-label="`${region.label}：${region.onlineServers} 在线，${region.offlineServers} 离线，点击展开 VPS 列表`"
              @mouseenter="enterRegion(region)"
              @mouseleave="leaveRegion"
              @click="expandRegion(region)"
              @keydown.enter.prevent="expandRegion(region)"
            >
              <circle :cx="region.x" :cy="region.y" r="20" class="shape-halo" filter="url(#lit-halo)" />
              <circle :cx="region.x" :cy="region.y" r="13" class="shape-fill" />
              <circle :cx="region.x" :cy="region.y" r="13" class="shape-edge" filter="url(#lit-glow)" />
            </g>

            <!-- 节点位置与地区名：光晕上的锚点，不是主角 -->
            <g
              v-for="region in litRegions"
              :key="`pin-${region.id}`"
              class="coverage-pin"
              :class="activeRegion?.id === region.id && 'is-active'"
              @mouseenter="enterRegion(region)"
              @mouseleave="leaveRegion"
              @click="expandRegion(region)"
            >
              <circle :cx="region.x" :cy="region.y" r="5.4" class="pin-halo" />
              <circle :cx="region.x" :cy="region.y" r="2.6" class="pin-core" />
              <text
                :x="region.x"
                :y="labelPositions.get(region.id) ?? region.y - 18"
                text-anchor="middle"
                class="coverage-label"
              >{{ region.label }}</text>
            </g>
          </svg>

          <div class="pointer-events-none absolute inset-x-0 top-0 flex flex-wrap items-center gap-1.5 p-2 sm:gap-2 sm:p-4">
            <span class="coverage-chip is-primary">
              <Icon icon="tabler:world" width="14" height="14" />
              点亮地图
            </span>
            <span class="coverage-chip">
              <span class="coverage-dot is-online" />
              {{ onlineServers }} 在线
            </span>
            <span v-if="offlineServers > 0" class="coverage-chip">
              <span class="coverage-dot is-offline" />
              {{ offlineServers }} 离线
            </span>
            <span class="coverage-chip is-optional">{{ litRegions.length }} 个地区</span>
            <span class="coverage-chip is-optional">{{ coverageRate }}% 覆盖</span>
            <span v-if="loadFailed" class="coverage-chip border-amber-400/40 text-amber-200">
              轮廓数据未加载，已退回圆片显示
            </span>
          </div>

          <!-- 鼠标靠近国家时跟随的简要 VPS 信息 -->
          <div
            v-if="tooltipVisible"
            class="coverage-tooltip pointer-events-none absolute z-20 w-56 rounded-xl border border-white/20 bg-slate-950/92 px-3 py-2 text-xs text-slate-100 shadow-2xl backdrop-blur-md"
            :style="{ left: `${pointer.x}px`, top: `${pointer.y}px` }"
          >
            <div class="flex items-center gap-1.5 font-semibold">
              <Icon icon="tabler:map-pin" width="13" height="13" class="text-cyan-300" />
              <span class="truncate">{{ tooltipTitle }}</span>
            </div>
            <div class="mt-1 flex items-center gap-2 text-[11px] text-slate-300">
              <span class="text-emerald-300">{{ tooltipOnline }} 在线</span>
              <span v-if="tooltipNodes.length - tooltipOnline > 0" class="text-rose-300">{{ tooltipNodes.length - tooltipOnline }} 离线</span>
              <span>{{ tooltipNodes.length }} 台 VPS</span>
            </div>
            <ul v-if="tooltipNodes.length" class="mt-1.5 space-y-0.5 border-t border-white/10 pt-1.5">
              <li v-for="node in tooltipNodes.slice(0, 6)" :key="node.uuid" class="flex items-center gap-1.5 text-[11px]">
                <span class="size-1.5 shrink-0 rounded-full" :class="node.online ? 'bg-emerald-400' : 'bg-rose-400'" />
                <span class="truncate">{{ node.name }}</span>
                <span v-if="node.group" class="ml-auto shrink-0 text-[10px] text-slate-400">{{ node.group }}</span>
              </li>
              <li v-if="tooltipNodes.length > 6" class="text-[10px] text-slate-400">
                还有 {{ tooltipNodes.length - 6 }} 台…
              </li>
            </ul>
          </div>

          <!-- 点击国家后展开的 VPS 下拉列表：每台一行，点行查看详细信息 -->
          <div v-if="expandedCountry" class="coverage-dropdown absolute right-3 top-12 z-30 w-[min(18rem,calc(100%-1.5rem))] rounded-xl border border-cyan-300/25 bg-slate-950/95 text-slate-100 shadow-2xl backdrop-blur-md">
            <div class="flex items-center gap-1.5 border-b border-white/10 px-3 py-2">
              <Icon icon="tabler:server" width="14" height="14" class="text-cyan-300" />
              <span class="min-w-0 flex-1 truncate text-xs font-semibold">{{ expandedCountry.title }}</span>
              <span class="shrink-0 text-[10px] text-slate-400">{{ expandedCountry.nodes.length }} 台</span>
              <button
                type="button"
                class="shrink-0 rounded p-0.5 text-slate-400 hover:bg-white/10 hover:text-white"
                aria-label="收起 VPS 列表"
                @click="closeDropdown"
              >
                <Icon icon="tabler:x" width="13" height="13" />
              </button>
            </div>
            <div class="flex items-center gap-2 px-3 py-1.5 text-[11px]">
              <span class="text-emerald-300">{{ expandedCountry.online }} 在线</span>
              <span v-if="expandedCountry.offline > 0" class="text-rose-300">{{ expandedCountry.offline }} 离线</span>
              <span class="ml-auto text-slate-400">点击节点查看详情</span>
            </div>
            <ul v-if="expandedCountry.nodes.length" class="dropdown-scroll max-h-56 space-y-0.5 overflow-y-auto border-t border-white/10 px-2 py-1.5">
              <li v-for="node in expandedCountry.nodes" :key="node.uuid">
                <button
                  type="button"
                  class="vps-row"
                  :aria-label="`查看 ${node.name} 详细信息`"
                  @click="openVps(node.uuid)"
                >
                  <span class="size-2 shrink-0 rounded-full" :class="node.online ? 'bg-emerald-400 shadow-[0_0_6px_rgb(52_211_153/0.9)]' : 'bg-rose-400 shadow-[0_0_6px_rgb(251_113_133/0.8)]'" />
                  <span class="min-w-0 flex-1 text-left">
                    <span class="block truncate text-[11px] font-semibold">{{ node.name }}</span>
                    <span v-if="node.group" class="block truncate text-[10px] text-slate-400">{{ node.group }}</span>
                  </span>
                  <span class="shrink-0 rounded px-1 py-0.5 text-[10px] font-semibold" :class="node.online ? 'bg-emerald-500/15 text-emerald-300' : 'bg-rose-500/15 text-rose-300'">
                    {{ node.online ? '在线' : '离线' }}
                  </span>
                  <Icon icon="tabler:chevron-left" width="12" height="12" class="shrink-0 rotate-180 text-slate-400" />
                </button>
              </li>
            </ul>
            <p v-else class="px-3 py-3 text-center text-[11px] text-slate-400">
              该地区暂无节点
            </p>
          </div>
        </div>

        <!-- 宽屏：可折叠的 REGIONS 侧栏 -->
        <aside class="legend-aside w-52 shrink-0 flex-col border-l border-white/10 bg-slate-950/40" :class="legendCollapsed && 'is-collapsed'">
          <div class="flex items-center gap-1 border-b border-white/10 px-2.5 py-2">
            <span class="text-[10px] font-bold tracking-[0.18em] text-cyan-200/70">REGIONS</span>
            <span class="ml-auto tabular-nums text-[10px] text-slate-400">{{ litRegions.length }}</span>
            <button
              type="button"
              class="ml-1 rounded p-0.5 text-slate-400 hover:bg-white/10 hover:text-slate-100"
              :aria-label="legendCollapsed ? '展开地区列表' : '收起地区列表'"
              @click="legendCollapsed = !legendCollapsed"
            >
              <Icon icon="tabler:arrow-left" width="13" height="13" :class="legendCollapsed ? '' : 'rotate-180'" />
            </button>
          </div>
          <template v-if="!legendCollapsed">
            <div class="flex gap-1 px-2 py-1.5">
              <button
                v-for="item in LEGEND_FILTERS"
                :key="item.key"
                type="button"
                class="legend-filter"
                :class="legendFilter === item.key && 'is-active'"
                @click="legendFilter = item.key"
              >
                {{ item.label }}
              </button>
            </div>
            <div class="legend-scroll min-h-0 flex-1 space-y-1 overflow-y-auto px-2 pb-2">
              <button
                v-for="region in legendRegions"
                :key="`legend-${region.id}`"
                type="button"
                class="coverage-legend-item"
                :class="[pinnedId === region.id && 'is-active', hoveredId === region.id && 'is-hovered']"
                :style="{ '--legend-color': ratePalette(region.rate).color }"
                :title="legendNodeNames(region)"
                @click="expandRegion(region)"
                @mouseenter="enterRegion(region)"
                @mouseleave="leaveRegion"
              >
                <img :src="`/images/flags/${region.code}.svg`" :alt="region.code" class="size-3.5 shrink-0 rounded-[2px] object-cover">
                <span class="truncate">{{ region.label }}</span>
                <span class="ml-auto tabular-nums text-[10px] opacity-80">{{ region.onlineServers }}/{{ region.servers }}</span>
              </button>
              <p v-if="!legendRegions.length" class="px-1 py-3 text-center text-[11px] text-slate-400">
                没有符合条件的地区
              </p>
            </div>
          </template>
        </aside>
      </div>

      <!-- 平板 / 手机：底部横向地区条，不再直接隐藏信息 -->
      <div class="legend-strip shrink-0 border-t border-white/10 bg-slate-950/50">
        <div class="flex items-center gap-1 px-2 pt-1.5">
          <span class="shrink-0 text-[10px] font-bold tracking-[0.16em] text-cyan-200/70">地区</span>
          <button
            v-for="item in LEGEND_FILTERS"
            :key="`strip-${item.key}`"
            type="button"
            class="legend-filter"
            :class="legendFilter === item.key && 'is-active'"
            @click="legendFilter = item.key"
          >
            {{ item.label }}
          </button>
          <span class="ml-auto shrink-0 tabular-nums text-[10px] text-slate-400">{{ litRegions.length }} 个</span>
        </div>
        <div class="legend-scroll flex gap-1.5 overflow-x-auto px-2 pb-2 pt-1.5">
          <button
            v-for="region in legendRegions"
            :key="`strip-${region.id}`"
            type="button"
            class="coverage-legend-item shrink-0"
            :class="pinnedId === region.id && 'is-active'"
            :style="{ '--legend-color': ratePalette(region.rate).color }"
            :title="legendNodeNames(region)"
            @click="expandRegion(region)"
          >
            <span class="coverage-legend-dot" />
            <span class="whitespace-nowrap">{{ region.label }}</span>
            <span class="tabular-nums text-[10px] opacity-80">{{ region.onlineServers }}/{{ region.servers }}</span>
          </button>
        </div>
      </div>
    </div>

    <div class="footer-bar flex shrink-0 flex-wrap items-center justify-between gap-1 border-t border-white/10 px-3 py-1.5 text-[11px] text-slate-300/80 sm:px-4 sm:py-2">
      <span>在线率 {{ onlineRate }}% · 共 {{ totalServers }} 台节点</span>
      <span class="footer-hint text-slate-400/70">悬停看 VPS · 点击国家展开列表 · 点节点看详情 · {{ appStore.lang === 'zh-CN' ? '轮廓：world-atlas 50m' : 'borders: world-atlas 50m' }}</span>
    </div>
  </div>
</template>

<style scoped>
.coverage-map {
  container-type: inline-size;
}

.coverage-texture {
  filter: saturate(1.1) contrast(1.1) brightness(0.62);
  opacity: 0.9;
}

.coverage-grid line {
  stroke: rgb(148 163 184 / 0.1);
  stroke-width: 1;
  vector-effect: non-scaling-stroke;
}

.coverage-base path {
  fill: rgb(148 163 184 / 0.06);
  stroke: rgb(148 163 184 / 0.18);
  stroke-width: 0.5;
  vector-effect: non-scaling-stroke;
}

.coverage-shape {
  cursor: pointer;
  outline: none;
  animation: lit-scan 0.62s cubic-bezier(0.22, 0.61, 0.36, 1) both;
  animation-delay: var(--scan-delay);
}

.shape-fill {
  fill: var(--lit-color);
  fill-opacity: 0.42;
  stroke: none;
  animation: lit-breathe 5.2s ease-in-out infinite;
  animation-delay: var(--scan-delay);
}

.shape-sheen {
  fill: url(#lit-sheen);
  pointer-events: none;
}

.shape-edge {
  fill: none;
  stroke: var(--lit-edge);
  stroke-width: 1.2;
  vector-effect: non-scaling-stroke;
}

.shape-halo {
  fill: none;
  stroke: var(--lit-halo);
  stroke-width: 6;
  stroke-opacity: 0.5;
  vector-effect: non-scaling-stroke;
}

.coverage-shape.is-hovered .shape-fill,
.coverage-shape.is-active .shape-fill,
.coverage-shape.is-expanded .shape-fill {
  fill-opacity: 0.62;
}

.coverage-shape.is-hovered .shape-edge,
.coverage-shape.is-active .shape-edge,
.coverage-shape.is-expanded .shape-edge {
  stroke-width: 2.4;
  stroke: rgb(255 255 255 / 0.95);
}

.coverage-shape.is-hovered .shape-halo,
.coverage-shape.is-active .shape-halo,
.coverage-shape.is-expanded .shape-halo {
  stroke-width: 10;
  stroke-opacity: 0.8;
}

.coverage-shape.is-dot .shape-fill {
  fill: var(--lit-color);
  fill-opacity: 0.45;
}

.coverage-pin {
  cursor: pointer;
}

.pin-halo {
  fill: var(--lit-halo, rgb(34 211 238));
  fill-opacity: 0.3;
}

.pin-core {
  fill: rgb(240 253 255 / 0.95);
  stroke: rgb(8 47 73 / 0.65);
  stroke-width: 1;
  vector-effect: non-scaling-stroke;
}

.coverage-pin.is-active .pin-core {
  fill: #fff;
}

.coverage-label {
  fill: rgb(226 232 240 / 0.95);
  font-size: 12px;
  font-weight: 700;
  paint-order: stroke;
  stroke: rgb(2 6 23 / 0.9);
  stroke-width: 2.8px;
  stroke-linejoin: round;
  pointer-events: none;
}

.coverage-chip {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  border: 1px solid rgb(148 163 184 / 0.24);
  border-radius: 999px;
  background: rgb(2 6 23 / 0.62);
  padding: 0.18rem 0.6rem;
  color: rgb(203 213 225 / 0.92);
  font-size: 11px;
  font-weight: 600;
  backdrop-filter: blur(10px);
}

.coverage-chip.is-primary {
  border-color: rgb(34 211 238 / 0.4);
  color: rgb(165 243 252 / 0.95);
  letter-spacing: 0.08em;
}

.coverage-dot {
  width: 0.36rem;
  height: 0.36rem;
  border-radius: 999px;
}

.coverage-dot.is-online {
  background: rgb(52 211 153);
  box-shadow: 0 0 8px rgb(52 211 153 / 0.9);
}

.coverage-dot.is-offline {
  background: rgb(251 113 133);
  box-shadow: 0 0 8px rgb(251 113 133 / 0.8);
}

.coverage-dropdown {
  animation: dropdown-in 0.2s cubic-bezier(0.22, 0.61, 0.36, 1) both;
}

.vps-row {
  display: flex;
  width: 100%;
  align-items: center;
  gap: 0.45rem;
  border: 1px solid transparent;
  border-radius: 0.5rem;
  padding: 0.3rem 0.4rem;
  transition:
    border-color 0.18s ease,
    background 0.18s ease;
}

.vps-row:hover {
  border-color: rgb(34 211 238 / 0.5);
  background: rgb(8 47 73 / 0.7);
}

.dropdown-scroll,
.legend-scroll {
  scrollbar-width: thin;
  scrollbar-color: rgb(148 163 184 / 0.35) transparent;
}

.coverage-legend-item {
  display: flex;
  width: 100%;
  align-items: center;
  gap: 0.4rem;
  border: 1px solid rgb(148 163 184 / 0.18);
  border-radius: 0.5rem;
  background: rgb(2 6 23 / 0.55);
  padding: 0.24rem 0.42rem;
  color: rgb(226 232 240 / 0.9);
  font-size: 11px;
  font-weight: 600;
  text-align: left;
  backdrop-filter: blur(8px);
  transition:
    border-color 0.2s ease,
    background 0.2s ease;
}

.legend-strip .coverage-legend-item {
  width: auto;
  border-radius: 999px;
  padding: 0.2rem 0.6rem;
}

.coverage-legend-item:hover,
.coverage-legend-item.is-hovered,
.coverage-legend-item.is-active {
  border-color: rgb(34 211 238 / 0.55);
  background: rgb(8 47 73 / 0.72);
}

.coverage-legend-dot {
  width: 0.4rem;
  height: 0.4rem;
  flex: none;
  border-radius: 999px;
  background: var(--legend-color, rgb(94 234 212));
  box-shadow: 0 0 8px var(--legend-color, rgb(94 234 212));
}

.legend-filter {
  border: 1px solid rgb(148 163 184 / 0.2);
  border-radius: 999px;
  background: rgb(2 6 23 / 0.5);
  padding: 0.1rem 0.45rem;
  color: rgb(203 213 225 / 0.85);
  font-size: 10px;
  font-weight: 600;
  transition:
    border-color 0.2s ease,
    background 0.2s ease;
}

.legend-filter.is-active {
  border-color: rgb(34 211 238 / 0.55);
  background: rgb(8 47 73 / 0.8);
  color: rgb(165 243 252);
}

.legend-aside {
  display: flex;
}

.legend-aside.is-collapsed {
  width: 2.75rem;
}

.legend-strip {
  display: none;
}

/* 宽度由组件自身决定，不依赖浏览器视口 */
@container (max-width: 899px) {
  .legend-aside {
    display: none;
  }

  .legend-strip {
    display: block;
  }
}

/* 窄屏：地图按 2:1 完整显示，下拉列表改到底部避免挡住地图 */
@container (max-width: 699px) {
  .map-host {
    flex: none;
    align-self: flex-start;
    min-height: 11rem;
    aspect-ratio: 2 / 1;
  }

  .coverage-label {
    font-size: 15px;
    stroke-width: 3.4px;
  }

  .coverage-chip.is-optional {
    display: none;
  }

  .coverage-dropdown {
    position: fixed;
    right: 0.75rem;
    bottom: 0.75rem;
    left: 0.75rem;
    top: auto;
    width: auto;
  }

  .footer-hint {
    display: none;
  }
}

@keyframes lit-scan {
  0% {
    opacity: 0;
  }

  100% {
    opacity: 1;
  }
}

@keyframes lit-breathe {
  0%,
  100% {
    fill-opacity: 0.36;
  }

  50% {
    fill-opacity: 0.55;
  }
}

@keyframes dropdown-in {
  0% {
    opacity: 0;
    transform: translateY(-8px);
  }

  100% {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (prefers-reduced-motion: reduce) {
  .coverage-shape,
  .coverage-dropdown {
    animation: none;
  }

  .shape-fill {
    animation: none;
    fill-opacity: 0.45;
  }
}
</style>
