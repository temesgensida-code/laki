<script>
	import {
		Pause,
		Play,
		StopCircle,
		Gauge,
		Clock,
		Timer,
		Activity,
		Layers
	} from '@lucide/svelte';
	import { formatBytes, formatSpeed, formatEta, formatDuration } from '$lib/utils/formatters.js';
	import { theme } from '$lib/utils/theme.svelte.js';
	import { playChime } from '$lib/utils/sound.js';

	let {
		stats = null,
		isPaused = false,
		isSender = false,
		onTogglePause = () => {},
		onCancel = () => {}
	} = $props();

	let progressPercent = $derived(stats?.progress ? stats.progress.toFixed(1) : '0.0');

	function handlePause() {
		playChime('click');
		onTogglePause();
	}

	function handleCancel() {
		playChime('click');
		onCancel();
	}
</script>

<div
	class="w-full rounded-md p-5 sm:p-6 border edgy-card transition-colors duration-200 {theme.current === 'dark'
		? 'bg-[#21262F] border-[#57707A]/40'
		: 'bg-[#ECEAE9] border-[#C5BAC4]'}"
>
	<!-- Top Row: Status badge, Route badge, and Actions -->
	<div class="flex flex-wrap items-center justify-between gap-3 mb-4">
		<div class="flex flex-wrap items-center gap-2">
			{#if isPaused}
				<span
					class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-sm text-xs font-semibold border {theme.current === 'dark'
						? 'bg-[#16191E] border-amber-500/40 text-amber-400'
						: 'bg-[#DFDCDB] border-amber-600/40 text-amber-700'}"
				>
					<Pause class="w-3 h-3" />
					<span>Transfer Paused</span>
				</span>
			{:else if stats?.networkQuality === 'reconnecting'}
				<span
					class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-sm text-xs font-semibold border animate-pulse {theme.current === 'dark'
						? 'bg-[#16191E] border-orange-500/40 text-orange-400'
						: 'bg-[#DFDCDB] border-orange-600/40 text-orange-700'}"
				>
					<Activity class="w-3 h-3" />
					<span>Reconnecting link...</span>
				</span>
			{:else if stats?.networkQuality === 'stalled'}
				<span
					class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-sm text-xs font-semibold border {theme.current === 'dark'
						? 'bg-[#16191E] border-amber-500/40 text-amber-400'
						: 'bg-[#DFDCDB] border-amber-600/40 text-amber-700'}"
				>
					<Activity class="w-3 h-3" />
					<span>Buffering stream...</span>
				</span>
			{:else}
				<span
					class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-sm text-xs font-semibold border {theme.current === 'dark'
						? 'bg-[#16191E] border-[#57707A]/60 text-[#DEDCDC]'
						: 'bg-[#DFDCDB] border-[#C5BAC4] text-[#191D23]'}"
				>
					<span class="w-1.5 h-1.5 rounded-full bg-[#57707A] animate-pulse"></span>
					<span>{isSender ? 'Streaming Chunks to Receiver' : 'Receiving WebRTC Stream'}</span>
				</span>
			{/if}

			<!-- Route Type Badge: Direct P2P vs Metered TURN Relay vs Stream Tunnel -->
			{#if stats?.routeType === 'tunnel'}
				<span
					class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-sm text-xs font-mono font-semibold border {theme.current === 'dark'
						? 'bg-[#16191E] border-blue-500/50 text-blue-300'
						: 'bg-[#DFDCDB] border-blue-600/50 text-blue-800'}"
					title="Streaming through fail-safe HTTPS Server Stream Tunnel"
				>
					<span class="w-1.5 h-1.5 rounded-full bg-blue-400"></span>
					<span>Server Tunnel (HTTPS)</span>
				</span>
			{:else if stats?.routeType === 'relay'}
				<span
					class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-sm text-xs font-mono font-semibold border {theme.current === 'dark'
						? 'bg-[#16191E] border-amber-500/50 text-amber-300'
						: 'bg-[#DFDCDB] border-amber-600/50 text-amber-800'}"
					title="WebRTC traversing Metered.ca TURN relay server"
				>
					<span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
					<span>TURN Relay ({stats?.relayProtocol?.toUpperCase() || 'UDP'})</span>
				</span>
			{:else if stats?.connectionStatus === 'connected'}
				<span
					class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-sm text-xs font-mono font-semibold border {theme.current === 'dark'
						? 'bg-[#16191E] border-emerald-500/50 text-emerald-300'
						: 'bg-[#DFDCDB] border-emerald-600/50 text-emerald-800'}"
					title="Direct peer-to-peer connection without relay intermediary"
				>
					<span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
					<span>Direct P2P</span>
				</span>
			{/if}
		</div>

		<!-- Action controls: Pause / Resume & Cancel -->
		<div class="flex items-center gap-2">
			<button
				type="button"
				onclick={handlePause}
				class="flex items-center gap-1.5 px-3 py-1.5 rounded-md text-xs font-semibold edgy-btn cursor-pointer {isPaused
					? 'bg-emerald-600 hover:bg-emerald-500 text-white border border-emerald-500'
					: (theme.current === 'dark'
						? 'bg-[#16191E] hover:bg-[#191D23] text-[#DEDCDC] border border-[#57707A]/50 hover:border-[#7B919C]'
						: 'bg-[#DFDCDB] hover:bg-[#D2CECE] text-[#191D23] border border-[#C5BAC4] hover:border-[#7B919C]')}"
				title={isPaused ? 'Resume transfer' : 'Pause transfer'}
			>
				{#if isPaused}
					<Play class="w-3.5 h-3.5 fill-white" />
					<span>Resume</span>
				{:else}
					<Pause class="w-3.5 h-3.5" />
					<span>Pause</span>
				{/if}
			</button>

			<button
				type="button"
				onclick={handleCancel}
				class="p-1.5 rounded-md edgy-btn cursor-pointer border {theme.current === 'dark'
					? 'bg-[#16191E] hover:bg-rose-950/40 text-[#989DAA] hover:text-rose-400 border-[#57707A]/50 hover:border-rose-700/50'
					: 'bg-[#DFDCDB] hover:bg-rose-100 text-[#57707A] hover:text-rose-600 border-[#C5BAC4] hover:border-rose-400'}"
				title="Abort transfer"
				aria-label="Abort transfer"
			>
				<StopCircle class="w-4 h-4" />
			</button>
		</div>
	</div>

	<!-- Main Progress Bar -->
	<div class="mb-5">
		<div class="flex flex-wrap items-baseline justify-between gap-2 mb-2">
			<span
				class="text-3xl font-extrabold tracking-tight font-mono tabular-nums {theme.current === 'dark'
					? 'text-[#DEDCDC]'
					: 'text-[#191D23]'}"
			>
				{progressPercent}%
			</span>
			<span
				class="text-xs font-mono tabular-nums {theme.current === 'dark'
					? 'text-[#989DAA]'
					: 'text-[#57707A]'}"
			>
				{formatBytes(stats?.bytesTransferred || 0)} / {formatBytes(stats?.totalBytes || 0)}
			</span>
		</div>

		<!-- The Edgy Progress Bar Container -->
		<div
			class="w-full h-3 rounded-sm p-0.5 overflow-hidden border relative transition-colors {theme.current === 'dark'
				? 'bg-[#16191E] border-[#57707A]/50'
				: 'bg-[#DFDCDB] border-[#C5BAC4]'}"
			role="progressbar"
			aria-valuenow={Math.round(stats?.progress || 0)}
			aria-valuemin="0"
			aria-valuemax="100"
		>
			<div
				class="h-full rounded-none transition-[width,background-color] duration-300 ease-out relative overflow-hidden {isPaused
					? 'bg-amber-500'
					: 'bg-[#57707A]'}"
				style="width: {Math.max(1, Math.min(100, stats?.progress || 0))}%;"
			>
				{#if !isPaused}
					<div class="absolute inset-0 bg-gradient-to-r from-transparent via-white/20 to-transparent animate-shimmer"></div>
				{/if}
			</div>
		</div>
	</div>

	<!-- Telemetry Grid: Speed, ETA, Elapsed, Chunk status (Edgy Cards) -->
	<div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 sm:gap-3">
		<!-- Tile 1: Speed -->
		<div
			class="p-3 rounded-sm border transition-colors {theme.current === 'dark'
				? 'bg-[#16191E] border-[#57707A]/30'
				: 'bg-[#DFDCDB] border-[#C5BAC4]'}"
		>
			<div class="flex items-center gap-1.5 text-xs mb-1 {theme.current === 'dark' ? 'text-[#989DAA]' : 'text-[#57707A]'}">
				<Gauge class="w-3.5 h-3.5 text-[#57707A]" />
				<span>Transfer Speed</span>
			</div>
			<div class="text-sm sm:text-base font-bold font-mono tabular-nums {theme.current === 'dark' ? 'text-[#DEDCDC]' : 'text-[#191D23]'}">
				{formatSpeed(stats?.speed || 0)}
			</div>
		</div>

		<!-- Tile 2: Estimated Time Remaining -->
		<div
			class="p-3 rounded-sm border transition-colors {theme.current === 'dark'
				? 'bg-[#16191E] border-[#57707A]/30'
				: 'bg-[#DFDCDB] border-[#C5BAC4]'}"
		>
			<div class="flex items-center gap-1.5 text-xs mb-1 {theme.current === 'dark' ? 'text-[#989DAA]' : 'text-[#57707A]'}">
				<Timer class="w-3.5 h-3.5 text-[#7B919C]" />
				<span>ETA Remaining</span>
			</div>
			<div class="text-sm sm:text-base font-bold font-mono tabular-nums {theme.current === 'dark' ? 'text-[#DEDCDC]' : 'text-[#191D23]'}">
				{formatEta(stats?.eta || 0)}
			</div>
		</div>

		<!-- Tile 3: Elapsed Time -->
		<div
			class="p-3 rounded-sm border transition-colors {theme.current === 'dark'
				? 'bg-[#16191E] border-[#57707A]/30'
				: 'bg-[#DFDCDB] border-[#C5BAC4]'}"
		>
			<div class="flex items-center gap-1.5 text-xs mb-1 {theme.current === 'dark' ? 'text-[#989DAA]' : 'text-[#57707A]'}">
				<Clock class="w-3.5 h-3.5 text-[#989DAA]" />
				<span>Elapsed Time</span>
			</div>
			<div class="text-sm sm:text-base font-bold font-mono tabular-nums {theme.current === 'dark' ? 'text-[#DEDCDC]' : 'text-[#191D23]'}">
				{formatDuration(stats?.elapsedTime || 0)}
			</div>
		</div>

		<!-- Tile 4: Chunks / Slices -->
		<div
			class="p-3 rounded-sm border transition-colors {theme.current === 'dark'
				? 'bg-[#16191E] border-[#57707A]/30'
				: 'bg-[#DFDCDB] border-[#C5BAC4]'}"
		>
			<div class="flex items-center gap-1.5 text-xs mb-1 {theme.current === 'dark' ? 'text-[#989DAA]' : 'text-[#57707A]'}">
				<Layers class="w-3.5 h-3.5 text-[#57707A]" />
				<span>Chunks Streamed</span>
			</div>
			<div class="text-sm sm:text-base font-bold font-mono tabular-nums {theme.current === 'dark' ? 'text-[#DEDCDC]' : 'text-[#191D23]'}">
				{stats?.currentChunk || 0} / {stats?.totalChunks || 0}
			</div>
		</div>
	</div>

	<!-- Backpressure Flow Control Status Bar (Sender only) -->
	{#if isSender && (stats?.bufferPercentage || 0) > 20}
		<div class="mt-3 pt-3 border-t flex items-center justify-between text-xs font-mono tabular-nums {theme.current === 'dark' ? 'border-[#57707A]/30 text-[#989DAA]' : 'border-[#C5BAC4] text-[#57707A]'}">
			<span>Buffer Watermark Pressure</span>
			<span class="font-bold">{(stats?.bufferPercentage || 0).toFixed(0)}%</span>
		</div>
	{/if}
</div>
