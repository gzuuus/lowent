<script lang="ts">
	import Menu from '@lucide/svelte/icons/menu';
	import ThemeToggle from './ThemeToggle.svelte';
	import AccountLoginDialog from './AccountLoginDialog.svelte';
	import ProfileCard from './ProfileCard.svelte';
	import { activeAccount, logout } from '$lib/services/accountManager.svelte';
	import { buttonVariants } from './ui/button/index.js';
	import * as Sheet from './ui/sheet/index.js';
	import LogOut from '@lucide/svelte/icons/log-out';
	import Button from './ui/button/button.svelte';
</script>

<header class="fixed top-0 right-0 left-0 z-50 transition-opacity duration-500">
	<div class="flex h-14 items-center justify-between px-4 py-4 sm:px-6">
		<!-- Logo -->
		<a
			href="/"
			class="hero-text flex items-center space-x-2 text-lg font-semibold text-[#0A0A0A] transition-transform duration-200 hover:scale-105 hover:text-cyan-400 dark:text-[#C3C3C3]"
		>
			Nostr app
		</a>

		<!-- Desktop Navigation -->
		<div class="hidden items-center space-x-4 sm:flex sm:space-x-6">
			<!-- Navigation Links -->
			<!-- <nav class="flex items-center space-x-4 text-base font-normal sm:space-x-6">
				<a
					href="/about"
					class="{isActivePath('/about')
						? 'text-purple-400'
						: 'text-[#0A0A0A] hover:text-purple-400 dark:text-[#C3C3C3]'} transition-colors"
				>
					About
				</a>
			</nav> -->
			<div class="flex items-center gap-2 sm:gap-4">
				{#if $activeAccount}
					<div class="hidden items-center gap-2 sm:flex sm:gap-3">
						<ProfileCard pubkey={$activeAccount.pubkey} />
					</div>
					<Button variant="ghost" size="icon" onclick={logout} aria-label="Logout">
						<LogOut class="h-4 w-4" />
					</Button>
				{:else}
					<div class="hidden sm:block">
						<AccountLoginDialog />
					</div>
				{/if}
			</div>
			<!-- Theme Toggle -->
			<div class="flex items-center space-x-2">
				<ThemeToggle />
			</div>
		</div>

		<!-- Mobile Menu Button -->
		<div class="flex items-center space-x-2 sm:hidden">
			<ThemeToggle />
			<Sheet.Root>
				<Sheet.Trigger class={buttonVariants({ variant: 'ghost', size: 'icon' })} aria-label="Menu">
					<Menu class="h-5 w-5" />
				</Sheet.Trigger>
				<Sheet.Content side="right" class="w-[300px] p-6 sm:w-[400px]">
					<div class="py-4">
						<!-- Mobile Navigation Links -->

						<!-- <nav class="flex flex-col space-y-1">
							<a
								href="/about"
								class="rounded-md px-4 py-3 text-base font-normal {isActivePath('/about')
									? 'bg-purple-500/10 text-purple-400'
									: 'text-[#0A0A0A] hover:bg-purple-500/10 hover:text-purple-400 dark:text-[#C3C3C3]'} transition-colors"
							>
								About
							</a>
						</nav> -->
						<div class="mt-8 border-t pt-6">
							{#if $activeAccount}
								<div class="flex flex-col gap-4 px-2">
									<ProfileCard pubkey={$activeAccount.pubkey} />
								</div>
							{:else}
								<div class="px-2">
									<AccountLoginDialog />
								</div>
							{/if}
						</div>
					</div>
				</Sheet.Content>
			</Sheet.Root>
		</div>
	</div>
</header>
