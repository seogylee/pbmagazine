<svelte:head>
	<title>PB Magazine | 피클볼 플랫폼</title>
	<meta name="description" content="피클볼을 위한 모든 것 - 코트 예약, 커뮤니티, 정보" />
	<meta property="og:title" content="PB Magazine | 피클볼 플랫폼" />
	<meta property="og:description" content="피클볼을 위한 모든 것 - 코트 예약, 커뮤니티, 정보" />
	<meta property="og:type" content="website" />
</svelte:head>

<div class="min-h-screen bg-white">
	<!-- Hero -->
	<header class="relative overflow-hidden bg-gradient-to-br from-green-50 to-blue-50">
		<div class="mx-auto max-w-5xl px-6 py-20 text-center sm:py-28">
			<h1 class="text-4xl font-extrabold tracking-tight text-gray-900 sm:text-5xl">
				PB Magazine
			</h1>
			<p class="mt-4 text-lg text-gray-600 sm:text-xl">
				피클볼을 위한 모든 것
			</p>
		</div>
	</header>

	<!-- Services -->
	<section class="mx-auto max-w-5xl px-6 py-16">
		<h2 class="mb-10 text-center text-2xl font-bold text-gray-900">서비스</h2>

		<div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
			<!-- OpenPlay -->
			<a
				href="https://play.pbmagazine.cc"
				class="group rounded-2xl border border-gray-200 bg-white p-8 shadow-sm transition-all hover:border-green-300 hover:shadow-md"
			>
				<div class="mb-4 flex h-12 w-12 items-center justify-center rounded-xl bg-green-100 text-2xl">
					<svg class="h-6 w-6 text-green-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />
					</svg>
				</div>
				<h3 class="text-lg font-bold text-gray-900 group-hover:text-green-700">OpenPlay</h3>
				<p class="mt-2 text-sm text-gray-500">
					피클볼 코트 실시간 예약 시스템
				</p>
				<span class="mt-4 inline-flex items-center gap-1 text-sm font-medium text-green-600 group-hover:text-green-700">
					바로가기
					<svg class="h-4 w-4 transition-transform group-hover:translate-x-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
					</svg>
				</span>
			</a>

			<!-- Coming Soon 1 -->
			<div class="rounded-2xl border border-dashed border-gray-200 bg-gray-50 p-8">
				<div class="mb-4 flex h-12 w-12 items-center justify-center rounded-xl bg-gray-100 text-2xl">
					<svg class="h-6 w-6 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 20H5a2 2 0 01-2-2V6a2 2 0 012-2h10a2 2 0 012 2v1m2 13a2 2 0 01-2-2V7m2 13a2 2 0 002-2V9a2 2 0 00-2-2h-2m-4-3H9M7 16h6M7 8h6v4H7V8z" />
					</svg>
				</div>
				<h3 class="text-lg font-bold text-gray-400">매거진</h3>
				<p class="mt-2 text-sm text-gray-400">피클볼 뉴스와 팁</p>
				<span class="mt-4 inline-block text-sm font-medium text-gray-300">준비중</span>
			</div>

			<!-- Coming Soon 2 -->
			<div class="rounded-2xl border border-dashed border-gray-200 bg-gray-50 p-8">
				<div class="mb-4 flex h-12 w-12 items-center justify-center rounded-xl bg-gray-100 text-2xl">
					<svg class="h-6 w-6 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z" />
					</svg>
				</div>
				<h3 class="text-lg font-bold text-gray-400">커뮤니티</h3>
				<p class="mt-2 text-sm text-gray-400">피클볼 동호회 및 모임</p>
				<span class="mt-4 inline-block text-sm font-medium text-gray-300">준비중</span>
			</div>
		</div>
	</section>

	<!-- Footer -->
	<footer class="border-t border-gray-100 bg-gray-50 py-8">
		<div class="mx-auto max-w-5xl px-6 text-center">
			<p class="text-sm text-gray-400">
				&copy; {new Date().getFullYear()} PB Magazine. All rights reserved.
			</p>
		</div>
	</footer>
</div>
