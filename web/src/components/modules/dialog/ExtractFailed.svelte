<script lang="ts">
	import AlertDialogContent from '#components/ui/alertDialog/AlertDialogContent.svelte';
	import AlertDialogDescription from '#components/ui/alertDialog/AlertDialogDescription.svelte';
	import AlertDialogOverlay from '#components/ui/alertDialog/AlertDialogOverlay.svelte';
	import AlertDialogPortal from '#components/ui/alertDialog/AlertDialogPortal.svelte';
	import AlertDialogRoot from '#components/ui/alertDialog/AlertDialogRoot.svelte';
	import AlertDialogTitle from '#components/ui/alertDialog/AlertDialogTitle.svelte';
	import ButtonComponent from '#components/ui/button/ButtonComponent.svelte';
	import TextLink from '#components/ui/text/TextLink.svelte';
	import { copyToClipboard } from '#lib/util/copyToClipboard.ts';
	import { CaretDownIcon, CaretRightIcon, WarningCircleIcon } from 'phosphor-svelte';

	let logOpen = $state(false);

	let copied = $state(false);

	let {
		error = $bindable(null)
	}: {
		error: string | null;
	} = $props();
</script>

<AlertDialogRoot
	bind:open={
		() => error !== null,
		(isOpen) => {
			if (!isOpen) {
				error = null;
			}
		}
	}
>
	<AlertDialogPortal>
		<AlertDialogOverlay />
		<AlertDialogContent>
			<WarningCircleIcon size="50px" class="text-white" />
			<AlertDialogTitle>Extract Failed</AlertDialogTitle>

			<AlertDialogDescription>
				This issue is mostly caused by cookies and/or links not supported by yt-dlp. See log for
				details.
			</AlertDialogDescription>

			<div class="rounded-lg bg-neutral-800 px-2 py-1 text-sm text-white">
				<button class="flex cursor-pointer items-center gap-2" onclick={() => (logOpen = !logOpen)}
					>{#if !logOpen}
						<CaretRightIcon />
					{:else}
						<CaretDownIcon />
					{/if} Show Logs</button
				>
				{#if logOpen}
					<div class="max-h-50 scrollbar-none overflow-y-auto p-2">
						<code>
							{error}
						</code>
					</div>
				{/if}
			</div>

			<AlertDialogDescription>
				Something went wrong? Tell us in the <TextLink
					href="https://github.com/Kuredew/grips/issues/new">new issue</TextLink
				>.
			</AlertDialogDescription>

			<ButtonComponent variant="primary" class="mt-4 w-full" onclick={() => (error = null)}
				>Okay</ButtonComponent
			>
		</AlertDialogContent>
	</AlertDialogPortal>
</AlertDialogRoot>
