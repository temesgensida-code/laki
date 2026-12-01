<script>
	import { onMount, onDestroy } from 'svelte';
	import Navbar from '$lib/components/Navbar.svelte';
	import DropZone from '$lib/components/DropZone.svelte';
	import ShareCard from '$lib/components/ShareCard.svelte';
	import FileCard from '$lib/components/FileCard.svelte';
	import TransferProgress from '$lib/components/TransferProgress.svelte';
	import StatusBanner from '$lib/components/StatusBanner.svelte';
	import SuccessCard from '$lib/components/SuccessCard.svelte';
	import QrModal from '$lib/components/QrModal.svelte';
	import GoogleConfigModal from '$lib/components/GoogleConfigModal.svelte';

	import { SignalingClient } from '$lib/webrtc/signalingClient.js';
	import { PeerJsSignalingClient } from '$lib/webrtc/peerjsSignalingClient.js';
	import { TransferEngine } from '$lib/webrtc/transferEngine.js';
	import { generateSessionId } from '$lib/utils/formatters.js';
	import { theme } from '$lib/utils/theme.svelte.js';
	import { playChime } from '$lib/utils/sound.js';
	import {
		Send,
		Download,
		Link2,
		ShieldCheck,
		Zap,
		RotateCcw,
		Sparkles,
		XCircle,
		AlertCircle
	} from '@lucide/svelte';

	const featureHighlights = [
		{
			title: 'Zero-Knowledge Relay',
			description:
				'File contents never touch a central storage server. Data is streamed in memory directly between browser RTCDataChannels.',
			icon: ShieldCheck,
			iconClass: 'text-[#57707A]'
		},
		{
			title: 'Backpressure Flow Control',
			description:
				'Adaptive 64 KB chunking with automated buffer watermarking prevents browser tab crashes during multi-gigabyte transfers.',
			icon: Zap,
			iconClass: 'text-[#7B919C]'
		},
		{
			title: 'Automatic Network Recovery',
			description:
				'Integrated ICE restarts, chunk sequence verification, and resilient retry mechanisms maintain your transfer even through Wi-Fi drops.',
			icon: RotateCcw,
			iconClass: 'text-[#989DAA]'
		}
	];

	/** @type {{ data?: { user?: { id: string, email: string, name: string, picture?: string } | null } }} */
	let { data } = $props();

	// Reactive state variables
	let activeTab = $state('send'); // 'send' | 'receive'
	let sessionId = $state('');
	let manualInputCode = $state('');
	let clientId = $state('');

	// Engine & Signaling instances
	/** @type {any | null} */
	let signaling = $state(null);
	/** @type {TransferEngine | null} */
	let engine = $state(null);

	// Transfer UI state
	let transferState = $state('idle'); // 'idle' | 'waiting-peer' | 'ready-to-accept' | 'transferring' | 'paused' | 'reconnecting' | 'completed' | 'error' | 'rejected'
	let isPaused = $state(false);
	let peerConnected = $state(false);
	let fileMeta = $state(null);
	let stats = $state(null);
	let completedResult = $state(null);
	let warningMessage = $state('');
	let errorMessage = $state('');

	// Cached ICE servers
	let cachedIceServers = $state([]);
	let iceFetchPromise = null;

	// Modals
	let showQrModal = $state(false);
	let showConfigModal = $state(false);

	// Computed share URL
	let shareUrl = $derived.by(() => {
		if (typeof window === 'undefined' || !sessionId) return '';
		return `${window.location.origin}/?session=${sessionId}`;
	});

	async function fetchIceServers() {
		if (cachedIceServers.length > 0) return cachedIceServers;
		if (iceFetchPromise) return iceFetchPromise;

		iceFetchPromise = (async () => {
			try {
				const res = await fetch('/api/ice');
				if (res.ok) {
					const data = await res.json();
					if (Array.isArray(data.iceServers) && data.iceServers.length > 0) {
						cachedIceServers = data.iceServers;
						return data.iceServers;
					}
				}
			} catch (err) {
				console.warn('[Laki] Could not load dynamic ICE servers, using defaults:', err);
			}
			return [];
		})();

		return iceFetchPromise;
	}

	onMount(async () => {
		clientId = 'client-' + Math.random().toString(36).substring(2, 9);

		// Pre-fetch Metered STUN/TURN ICE credentials
		await fetchIceServers();

		// Check if URL has ?session= or ?code= parameter or ?auth_error=
		const urlParams = new URLSearchParams(window.location.search);
		const urlSession = urlParams.get('session') || urlParams.get('code');
		const authError = urlParams.get('auth_error');

		if (authError) {
			if (authError === 'missing_credentials') {
				showConfigModal = true;
			} else {
				errorMessage = `Google authentication notice: ${decodeURIComponent(authError)}`;
			}

			// Clean up auth_error from URL
			if (window.history && window.history.replaceState) {
				urlParams.delete('auth_error');
				const remainder = urlParams.toString();
				const cleanUrl = window.location.pathname + (remainder ? `?${remainder}` : '');
				window.history.replaceState({}, '', cleanUrl);
			}
		}

		if (urlSession) {
			// Automatically join in receive mode
			activeTab = 'receive';
			sessionId = urlSession.trim();
			initReceiver(sessionId);
		} else {
			// Initialize default sender session ID
			sessionId = generateSessionId();
		}
	});

	onDestroy(() => {
		cleanup();
	});

	function cleanup() {
		if (engine) {
			engine.destroy();
			engine = null;
		}
		if (signaling) {
			signaling.destroy();
			signaling = null;
		}
	}

	// ----------------------------------------------------
	// SENDER WORKFLOW
	// ----------------------------------------------------
	async function handleFileSelected(file) {
		cleanup();
		if (!sessionId) {
			sessionId = generateSessionId();
		}

		peerConnected = false;
		errorMessage = '';
		warningMessage = '';
		completedResult = null;
		stats = null;

		const iceServers = await fetchIceServers();

		// Direct SSE + HTTP signaling client (immune to Firefox strict WebRTC blocking)
		signaling = new SignalingClient(sessionId, 'sender', clientId);

		engine = new TransferEngine(signaling, 'sender', iceServers);
		setupEngineListeners(engine);

		fileMeta = {
			name: file.name,
			size: file.size,
			type: file.type || 'application/octet-stream'
		};

		engine.setFileToSend(file);
		if (engine.fileMeta) {
			fileMeta = engine.fileMeta;
		}
	}

	// ----------------------------------------------------
	// RECEIVER WORKFLOW
	// ----------------------------------------------------
	function handleJoinSessionSubmit(e) {
		e?.preventDefault();
		const code = manualInputCode.trim();
		if (!code) return;

		let extractedId = code;
		if (code.includes('session=')) {
			try {
				const u = new URL(code);
				extractedId = u.searchParams.get('session') || code;
			} catch {
				const match = code.match(/session=([a-zA-Z0-9_-]+)/);
				if (match) extractedId = match[1];
			}
		}

		sessionId = extractedId;
		initReceiver(sessionId);
	}

	async function initReceiver(targetSessionId) {
		cleanup();
		peerConnected = false;
		errorMessage = '';
		warningMessage = '';
		completedResult = null;
		stats = null;
		fileMeta = null;

		const iceServers = await fetchIceServers();

		// Direct SSE + HTTP signaling client (immune to Firefox strict WebRTC blocking)
		signaling = new SignalingClient(targetSessionId, 'receiver', clientId);

		engine = new TransferEngine(signaling, 'receiver', iceServers);
		setupEngineListeners(engine);

		transferState = 'waiting-peer';
	}

	function handleAcceptTransfer() {
		if (engine) {
			engine.acceptTransfer();
		}
	}

	function handleRejectTransfer() {
		if (engine) {
			engine.rejectTransfer();
		}
	}

	// ----------------------------------------------------
	// ENGINE EVENTS
	// ----------------------------------------------------
	function setupEngineListeners(eng) {
		eng.on('state-change', (newState) => {
			transferState = newState;
			isPaused = newState === 'paused';
		});

		eng.on('peer-connected', () => {
			peerConnected = true;
			playChime('notify');
		});

		eng.on('file-meta-received', (meta) => {
			fileMeta = meta;
			playChime('notify');
		});

		eng.on('stats', (newStats) => {
			stats = newStats;
		});

		eng.on('warning', (msg) => {
			warningMessage = msg;
		});

		eng.on('error', (msg) => {
			errorMessage = msg;
		});

		eng.on('transfer-complete', (res) => {
			completedResult = { ...res, size: fileMeta?.size || res.totalBytes };
			playChime('success');
		});

		eng.on('file-received', (res) => {
			completedResult = res;
			playChime('success');
			try {
				const a = document.createElement('a');
				a.href = res.url;
				a.download = res.filename;
				document.body.appendChild(a);
				a.click();
				document.body.removeChild(a);
			} catch (err) {
				console.error('Auto download trigger failed:', err);
			}
		});
	}

	// Controls
	function handleTogglePause() {
		if (engine) {
			engine.togglePause();
		}
	}

	function handleCancel() {
		if (confirm('Are you sure you want to cancel the transfer?')) {
			cleanup();
			transferState = 'idle';
			peerConnected = false;
			fileMeta = null;
			stats = null;
			if (activeTab === 'send') {
				sessionId = generateSessionId();
			} else {
				sessionId = '';
			}
		}
	}

	function handleRetry() {
		errorMessage = '';
		warningMessage = '';
		if (engine) {
			engine.forceRetry();
		}
	}

	function resetAll() {
		cleanup();
		transferState = 'idle';
		peerConnected = false;
		fileMeta = null;
		stats = null;
		completedResult = null;
		errorMessage = '';
		warningMessage = '';
		manualInputCode = '';

		if (window.history.pushState) {
			const cleanUrl = window.location.protocol + '//' + window.location.host + window.location.pathname;
			window.history.pushState({ path: cleanUrl }, '', cleanUrl);
		}

		if (activeTab === 'send') {
			sessionId = generateSessionId();
		} else {
			sessionId = '';
		}
	}

	function switchTab(tab) {
		if (transferState === 'transferring') {
			if (!confirm('A transfer is in progress. Are you sure you want to switch?')) {
				return;
			}
		}
		playChime('click');
		activeTab = tab;
		resetAll();
	}
</script>

{#snippet stateFallbackCard(kind, title, description, buttonLabel)}
	<div
		class="w-full rounded-md p-6 sm:p-8 text-center border edgy-card animate-panel-enter transition-colors {theme.current === 'dark'
			? 'bg-[#21262F] border-[#57707A]/40 text-[#DEDCDC]'
			: 'bg-[#ECEAE9] border-[#C5BAC4] text-[#191D23]'}"
	>
		<div
			class="inline-flex items-center justify-center w-12 h-12 rounded-md border mb-4 {kind === 'error'
				? 'bg-rose-500/10 border-rose-500/30 text-rose-500'
				: (theme.current === 'dark'
					? 'bg-[#16191E] border-rose-900/50 text-rose-400'
					: 'bg-[#DFDCDB] border-rose-300 text-rose-700')}"
		>
			{#if kind === 'error'}
				<AlertCircle class="w-6 h-6" />
			{:else}
				<XCircle class="w-6 h-6" />
			{/if}
		</div>
		<h3 class="font-lexend text-base sm:text-lg font-bold tracking-tight mb-1.5">
			{title}
		</h3>
		<p class="text-xs sm:text-sm max-w-md mx-auto mb-5 {theme.current === 'dark' ? 'text-[#989DAA]' : 'text-[#57707A]'}">
			{description}
		</p>
		<button
			type="button"
			onclick={resetAll}
			class="px-5 py-2.5 rounded-md text-xs sm:text-sm font-semibold text-white edgy-btn cursor-pointer {theme.current === 'dark'
				? 'bg-[#57707A] hover:bg-[#7B919C] border border-[#7B919C]'
				: 'bg-[#57707A] hover:bg-[#191D23] border border-[#57707A]'}"
		>
			{buttonLabel}
		</button>
	</div>
{/snippet}

<div
	class="min-h-screen flex flex-col transition-colors duration-200 {theme.current === 'dark'
		? 'bg-[#191D23] text-[#DEDCDC]'
		: 'bg-[#DEDCDC] text-[#191D23]'}"
>
	<Navbar user={data?.user} />

	<main class="flex-1 max-w-4xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-10">
		<!-- Hero Title / Status -->
		<div class="text-center max-w-2xl mx-auto mb-6 sm:mb-8">
			<div
				class="inline-flex flex-wrap items-center justify-center gap-x-1.5 gap-y-0.5 px-2.5 sm:px-3 py-1 rounded-sm text-[11px] sm:text-xs font-mono mb-3 border transition-colors {theme.current === 'dark'
					? 'bg-[#16191E] text-[#989DAA] border-[#57707A]/40'
					: 'bg-[#DFDCDB] text-[#57707A] border-[#C5BAC4]'}"
			>
				<Sparkles class="w-3.5 h-3.5 text-[#57707A] shrink-0" />
				<span>Direct Peer-to-Peer Transfer</span>
				<span aria-hidden="true">•</span>
				<span class="whitespace-nowrap">End-to-End Encrypted</span>
			</div>
			<h1
				class="font-lexend text-5xl sm:text-7xl font-bold tracking-tight {theme.current === 'dark'
					? 'text-[#DEDCDC]'
					: 'text-[#191D23]'}"
			>
				Laki
			</h1>
		</div>

		<!-- Mode Switcher Tabs (Edgy Capsule) -->
		<div class="flex justify-center mb-6">
			<div
				role="tablist"
				aria-label="Transfer mode"
				class="inline-flex p-1 rounded-md border transition-colors {theme.current === 'dark'
					? 'bg-[#16191E] border-[#57707A]/40 shadow-inner'
					: 'bg-[#DFDCDB] border-[#C5BAC4] shadow-inner'}"
			>
				<button
					type="button"
					role="tab"
					aria-selected={activeTab === 'send'}
					onclick={() => switchTab('send')}
					class="flex items-center gap-2 px-5 py-2 rounded-md text-xs sm:text-sm font-semibold edgy-btn cursor-pointer {activeTab === 'send'
						? 'bg-[#57707A] text-white shadow-sm border border-[#7B919C]'
						: (theme.current === 'dark' ? 'text-[#989DAA] hover:text-[#DEDCDC] border border-transparent' : 'text-[#57707A] hover:text-[#191D23] border border-transparent')}"
				>
					<Send class="w-4 h-4" />
					<span>Send File</span>
				</button>
				<button
					type="button"
					role="tab"
					aria-selected={activeTab === 'receive'}
					onclick={() => switchTab('receive')}
					class="flex items-center gap-2 px-5 py-2 rounded-md text-xs sm:text-sm font-semibold edgy-btn cursor-pointer {activeTab === 'receive'
						? 'bg-[#57707A] text-white shadow-sm border border-[#7B919C]'
						: (theme.current === 'dark' ? 'text-[#989DAA] hover:text-[#DEDCDC] border border-transparent' : 'text-[#57707A] hover:text-[#191D23] border border-transparent')}"
				>
					<Download class="w-4 h-4" />
					<span>Receive File</span>
				</button>
			</div>
		</div>

		<!-- Notifications & Network Fluctuation Banners -->
		<StatusBanner
			warning={warningMessage}
			error={errorMessage}
			retryCount={engine?.retryAttempts || 0}
			onRetry={handleRetry}
			onReset={resetAll}
		/>

		<!-- ============================================== -->
		<!-- TAB 1: SENDER VIEW -->
		<!-- ============================================== -->
		{#if activeTab === 'send'}
			<div class="space-y-5" role="tabpanel" aria-label="Send File">
				<!-- Stage 1: No file chosen yet -->
				{#if transferState === 'idle'}
					<DropZone onFileSelected={handleFileSelected} />

				<!-- Stage 2: File chosen, waiting for receiver / ready -->
				{:else if transferState === 'waiting-peer' || transferState === 'ready-to-accept'}
					<ShareCard
						{shareUrl}
						{sessionId}
						{peerConnected}
						onShowQr={() => (showQrModal = true)}
					/>
					<FileCard {fileMeta} />

				<!-- Stage 3: Transfer in progress or paused -->
				{:else if transferState === 'transferring' || transferState === 'paused' || transferState === 'reconnecting'}
					<FileCard {fileMeta} />
					<TransferProgress
						{stats}
						{isPaused}
						isSender={true}
						onTogglePause={handleTogglePause}
						onCancel={handleCancel}
					/>

				<!-- Stage 4: Transfer completed -->
				{:else if transferState === 'completed'}
					<SuccessCard
						result={completedResult}
						isReceiver={false}
						onReset={resetAll}
					/>

				<!-- Stage 5: Receiver rejected -->
				{:else if transferState === 'rejected'}
					{@render stateFallbackCard(
						'rejected',
						'Transfer Declined',
						'The receiver declined this file transfer.',
						'Select Another File'
					)}

				<!-- Stage 6: Error fallback -->
				{:else if transferState === 'error'}
					{#if fileMeta}
						<FileCard {fileMeta} />
					{:else if !errorMessage}
						{@render stateFallbackCard(
							'error',
							'Transfer Interrupted',
							'An unexpected connection error interrupted the transfer.',
							'Select Another File'
						)}
					{/if}
				{/if}
			</div>

		<!-- ============================================== -->
		<!-- TAB 2: RECEIVER VIEW -->
		<!-- ============================================== -->
		{:else if activeTab === 'receive'}
			<div class="space-y-5" role="tabpanel" aria-label="Receive File">
				<!-- Stage 1: Awaiting manual session input if no session active -->
				{#if transferState === 'idle' && !sessionId}
					<form
						onsubmit={handleJoinSessionSubmit}
						class="w-full rounded-md p-6 sm:p-8 border edgy-card transition-colors {theme.current === 'dark'
							? 'bg-[#21262F] border-[#57707A]/40'
							: 'bg-[#ECEAE9] border-[#C5BAC4]'}"
					>
						<div class="flex items-center gap-2.5 mb-2">
							<div
								class="w-8 h-8 rounded-md border flex items-center justify-center shrink-0 {theme.current === 'dark'
									? 'bg-[#16191E] border-[#57707A]/60 text-[#7B919C]'
									: 'bg-[#DFDCDB] border-[#C5BAC4] text-[#57707A]'}"
							>
								<Link2 class="w-4 h-4" />
							</div>
							<h3 class="font-lexend text-base sm:text-lg font-bold tracking-tight {theme.current === 'dark' ? 'text-[#DEDCDC]' : 'text-[#191D23]'}">
								Enter Transfer Link or Code
							</h3>
						</div>
						<p class="text-xs sm:text-sm mb-5 leading-relaxed {theme.current === 'dark' ? 'text-[#989DAA]' : 'text-[#57707A]'}">
							Paste the share link or session code provided by the sender to connect and receive the file directly.
						</p>

						<label for="receive-session-input" class="sr-only">Transfer link or session code</label>
						<div class="flex flex-col sm:flex-row gap-3">
							<input
								id="receive-session-input"
								type="text"
								bind:value={manualInputCode}
								placeholder="e.g. swift-7k3m9 or full share link"
								class="flex-1 px-4 py-3 rounded-md font-mono text-sm border focus:outline-none focus:border-[#7B919C] edgy-focus transition-colors {theme.current === 'dark'
									? 'bg-[#16191E] border-[#57707A]/50 text-[#DEDCDC] placeholder-[#989DAA]/70'
									: 'bg-[#DFDCDB] border-[#C5BAC4] text-[#191D23] placeholder-[#57707A]/70'}"
								required
							/>
							<button
								type="submit"
								class="px-6 py-3 rounded-md text-white font-semibold text-xs sm:text-sm edgy-btn cursor-pointer shrink-0 {theme.current === 'dark'
									? 'bg-[#57707A] hover:bg-[#7B919C] border border-[#7B919C]'
									: 'bg-[#57707A] hover:bg-[#191D23] border border-[#57707A]'}"
							>
								Connect &amp; Receive
							</button>
						</div>
					</form>

				<!-- Stage 2: Connecting and waiting for sender to announce file -->
				{:else if transferState === 'waiting-peer'}
					<div
						class="w-full rounded-md p-8 sm:p-12 text-center border edgy-card transition-colors {theme.current === 'dark'
							? 'bg-[#21262F] border-[#57707A]/40 text-[#DEDCDC]'
							: 'bg-[#ECEAE9] border-[#C5BAC4] text-[#191D23]'}"
					>
						<div class="w-12 h-12 mx-auto mb-4 border-4 border-[#57707A]/30 border-t-[#57707A] rounded-full animate-spin"></div>
						<h3 class="font-lexend text-base sm:text-lg font-bold tracking-tight mb-1.5">
							{peerConnected ? 'Connected! Waiting for file details...' : 'Connecting to Sender...'}
						</h3>
						<p class="text-xs font-mono tabular-nums mb-5 {theme.current === 'dark' ? 'text-[#989DAA]' : 'text-[#57707A]'}">
							Session: {sessionId}
						</p>
						<button
							type="button"
							onclick={resetAll}
							class="px-4 py-2 rounded-md border text-xs font-semibold edgy-btn cursor-pointer {theme.current === 'dark'
								? 'bg-[#16191E] hover:bg-[#191D23] text-[#989DAA] hover:text-[#DEDCDC] border-[#57707A]/50 hover:border-[#7B919C]'
								: 'bg-[#DFDCDB] hover:bg-[#D2CECE] text-[#57707A] hover:text-[#191D23] border-[#C5BAC4] hover:border-[#7B919C]'}"
						>
							Cancel
						</button>
					</div>

				<!-- Stage 3: File details received -> unified FileCard prompt to accept or decline -->
				{:else if transferState === 'ready-to-accept'}
					<FileCard
						{fileMeta}
						isReceiver={true}
						isReadyToAccept={true}
						onAccept={handleAcceptTransfer}
						onReject={handleRejectTransfer}
					/>

				<!-- Stage 4: Transfer in progress or paused -->
				{:else if transferState === 'transferring' || transferState === 'paused' || transferState === 'reconnecting'}
					<FileCard {fileMeta} />
					<TransferProgress
						{stats}
						{isPaused}
						isSender={false}
						onTogglePause={handleTogglePause}
						onCancel={handleCancel}
					/>

				<!-- Stage 5: Received & Assembled -->
				{:else if transferState === 'completed'}
					<SuccessCard
						result={completedResult}
						isReceiver={true}
						onReset={resetAll}
					/>

				<!-- Stage 6: Declined -->
				{:else if transferState === 'rejected'}
					{@render stateFallbackCard(
						'rejected',
						'Transfer Declined',
						'You declined this file transfer.',
						'Receive Another File'
					)}

				<!-- Stage 7: Error fallback -->
				{:else if transferState === 'error'}
					{#if fileMeta}
						<FileCard {fileMeta} />
					{:else if !errorMessage}
						{@render stateFallbackCard(
							'error',
							'Connection Interrupted',
							'Unable to maintain connection with the sender.',
							'Receive Another File'
						)}
					{/if}
				{/if}
			</div>
		{/if}

		<!-- Security & Technical Features Footer Info (Unified Quieter Well Strip) -->
		<div class="mt-10 pt-6 border-t grid grid-cols-1 md:grid-cols-3 gap-3.5 text-left {theme.current === 'dark' ? 'border-[#57707A]/30' : 'border-[#C5BAC4]'}">
			{#each featureHighlights as item}
				{@const Icon = item.icon}
				<div
					class="p-4 rounded-md border transition-colors {theme.current === 'dark'
						? 'bg-[#16191E]/60 border-[#57707A]/30'
						: 'bg-[#ECEAE9]/70 border-[#C5BAC4]'}"
				>
					<div class="flex items-center gap-2 font-lexend text-xs font-bold mb-1.5 {theme.current === 'dark' ? 'text-[#DEDCDC]' : 'text-[#191D23]'}">
						<Icon class="w-4 h-4 {item.iconClass}" />
						<span>{item.title}</span>
					</div>
					<p class="text-xs leading-relaxed {theme.current === 'dark' ? 'text-[#989DAA]' : 'text-[#57707A]'}">
						{item.description}
					</p>
				</div>
			{/each}
		</div>
	</main>

	<!-- Footer -->
	<footer
		class="w-full border-t py-6 text-center text-xs font-mono transition-colors {theme.current === 'dark'
			? 'border-[#57707A]/30 text-[#989DAA]'
			: 'border-[#C5BAC4] text-[#57707A]'}"
	>
		Laki • Direct WebRTC Peer-to-Peer Protocol
	</footer>

	<!-- QR Code Modal for Mobile Sharing -->
	<QrModal
		isOpen={showQrModal}
		url={shareUrl}
		onClose={() => (showQrModal = false)}
	/>

	<!-- Google OAuth Setup Guide Modal -->
	<GoogleConfigModal
		isOpen={showConfigModal}
		onClose={() => (showConfigModal = false)}
	/>
</div>
