<script lang="ts">
import Icon from "@iconify/svelte";
import { onMount } from "svelte";
import { cubicOut } from "svelte/easing";
import { fade, fly } from "svelte/transition";
import { feedbackConfig } from "@/config";

let dismissed = $state(true);
let feedbackDone = $state(false);
let isOpen = $state(false);
let feedbackState = $state<"idle" | "submitting" | "animating" | "error">(
	"idle",
);
let lastChoice = $state<"yes" | "no" | null>(null);
let currentUrl = $state("");
let modalRef: HTMLDivElement | undefined = $state();

let showFeedback = $derived(feedbackConfig.enable && !feedbackDone);
let canSubmit = $derived(feedbackState === "idle");
let isError = $derived(feedbackState === "error");

onMount(() => {
	if (!localStorage.getItem("dns-warning-dismissed")) {
		dismissed = false;
	}
	if (localStorage.getItem("dns-feedback-submitted")) {
		feedbackDone = true;
	}
});

$effect(() => {
	if (isOpen) {
		document.documentElement.style.overflow = "hidden";
		const firstBtn = modalRef?.querySelector<HTMLButtonElement>("button");
		firstBtn?.focus();
	} else {
		document.documentElement.style.overflow = "";
	}
	return () => {
		document.documentElement.style.overflow = "";
	};
});

function dismissBar() {
	dismissed = true;
	localStorage.setItem("dns-warning-dismissed", "1");
}

function openModal() {
	currentUrl = window.location.href;
	isOpen = true;
}

function closeModal() {
	isOpen = false;
	if (feedbackState === "error") {
		feedbackState = "idle";
		lastChoice = null;
	}
}

function handleOverlayClick(e: MouseEvent) {
	if (e.target === e.currentTarget) closeModal();
}

function handleKeydown(e: KeyboardEvent) {
	if (e.key === "Escape" && feedbackState !== "submitting") closeModal();
}

async function submitFeedback(choice: "yes" | "no") {
	if (!canSubmit) return;
	feedbackState = "submitting";
	lastChoice = choice;

	if (feedbackConfig.debug) {
		feedbackState = "animating";
		setTimeout(() => {
			feedbackDone = true;
			localStorage.setItem("dns-feedback-submitted", "1");
		}, 1500);
		return;
	}

	try {
		const resp = await fetch(feedbackConfig.apiEndpoint, {
			method: "POST",
			headers: { "Content-Type": "application/json" },
			body: JSON.stringify({
				url: currentUrl,
				choice,
				timestamp: new Date().toISOString(),
			}),
		});
		if (!resp.ok) throw new Error(`HTTP ${resp.status}`);
		feedbackState = "animating";
		setTimeout(() => {
			feedbackDone = true;
			localStorage.setItem("dns-feedback-submitted", "1");
		}, 1500);
	} catch (err) {
		console.error("[DNS Feedback]", err);
		feedbackState = "error";
		setTimeout(() => {
			feedbackState = "idle";
			lastChoice = null;
		}, 3000);
	}
}
</script>

{#if !dismissed}
<div id="dns-warning-banner" class="sticky top-0 z-[100] w-full bg-gradient-to-r from-amber-50/95 via-amber-50/90 to-amber-50/95 dark:from-amber-950/80 dark:via-amber-950/75 dark:to-amber-950/80 backdrop-blur-md border-b border-amber-200/60 dark:border-amber-700/40 text-amber-900 dark:text-amber-100 px-4 py-3 text-sm text-center">
  <div class="select-none flex items-center justify-center gap-2 max-w-[var(--page-width)] mx-auto flex-wrap">
    <Icon icon="material-symbols:info-outline-rounded" class="pointer-events-none shrink-0 text-lg" aria-hidden="true" />
    <span class="text-balance">本站近期遭到反诈部门 DNS 污染，可能无法正常访问。如有需要可开启代理或使用国外 DNS 服务器。</span>

    {#if showFeedback}
      <button
        onclick={openModal}
        class="shrink-0 btn-plain scale-animation rounded-lg h-7 px-2.5 flex items-center gap-1 text-xs font-medium text-amber-600 dark:text-amber-400 hover:text-amber-800 dark:hover:text-amber-200 active:scale-90"
        aria-label="反馈"
      >
        <Icon icon="material-symbols:feedback-outline-rounded" class="text-sm" aria-hidden="true" />
        <span>反馈</span>
      </button>
    {/if}

    <!-- close button -->
    <button
      onclick={dismissBar}
      class="select-auto shrink-0 btn-plain scale-animation rounded-lg w-7 h-7 flex items-center justify-center text-amber-600 dark:text-amber-400 hover:text-amber-800 dark:hover:text-amber-200 active:scale-90"
      aria-label="关闭通知"
    >
      <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg>
    </button>
  </div>
</div>

<!-- Modal -->
{#if isOpen}
<!-- svelte-ignore a11y_no_static_element_interactions -->
<div
  role="presentation"
  class="fixed inset-0 z-[200] bg-black/30 dark:bg-black/50 backdrop-blur-sm"
  transition:fade={{ duration: 100 }}
  onclick={handleOverlayClick}
  aria-hidden="true"
></div>

<!-- svelte-ignore a11y_no_static_element_interactions -->
<div
  role="dialog"
  aria-modal="true"
  aria-label="站点反馈"
  class="fixed inset-0 z-[210] flex items-center justify-center p-4"
  onkeydown={handleKeydown}
  onclick={handleOverlayClick}
>
  <!-- svelte-ignore a11y_no_static_element_interactions -->
  <div
    bind:this={modalRef}
    class="w-full max-w-sm rounded-[var(--radius-large)] border border-black/5 dark:border-white/5
           bg-[var(--card-bg)] shadow-xl dark:shadow-none"
    transition:fly={{ duration: 150, y: 6, easing: cubicOut }}
  >
    <!-- Header -->
    <div class="flex items-center justify-between px-5 pt-5 pb-3 border-b border-[var(--line-color)]">
      <h3 class="text-base font-semibold text-90">
        DNS 污染反馈
      </h3>
      <button
        onclick={closeModal}
        class="-mr-1 btn-plain scale-animation w-8 h-8 rounded-lg flex items-center justify-center"
        aria-label="关闭"
      >
        <Icon icon="material-symbols:close-rounded" class="text-xl" aria-hidden="true" />
      </button>
    </div>

    <!-- Body -->
    <div class="px-5 py-6">
      {#if feedbackState === "animating"}
        <div class="flex flex-col items-center gap-3 py-4">
          <Icon
            icon="material-symbols:check-circle-rounded"
            class="text-4xl text-green-500 dark:text-green-400 success-icon"
            aria-hidden="true"
          />
          <p class="text-sm text-50 text-center">
            感谢你的反馈！
          </p>
        </div>
      {:else}
        <p class="text-sm text-50 text-center mb-5">
          本站是否能够在你所在地区被正常访问
        </p>

        {#if isError}
          <p class="text-xs text-red-500 dark:text-red-400 text-center -mt-3 mb-4">提交失败，请稍后重试</p>
        {/if}

        <div class="flex gap-3 justify-center">
          <button
            onclick={() => submitFeedback("yes")}
            disabled={!canSubmit}
            class="feedback-option"
            class:feedback-option--active={lastChoice === "yes" && feedbackState !== "idle"}
            class:feedback-option--disabled={!canSubmit}
            aria-label="可以访问"
          >
            <Icon icon="material-symbols:thumb-up-outline-rounded" class="text-lg" aria-hidden="true" />
            <span>是</span>
          </button>
          <button
            onclick={() => submitFeedback("no")}
            disabled={!canSubmit}
            class="feedback-option"
            class:feedback-option--active={lastChoice === "no" && feedbackState !== "idle"}
            class:feedback-option--disabled={!canSubmit}
            aria-label="无法访问"
          >
            <Icon icon="material-symbols:thumb-down-outline-rounded" class="text-lg" aria-hidden="true" />
            <span>否</span>
          </button>
        </div>
      {/if}
    </div>
  </div>
</div>
{/if}
{/if}

<style>
  .success-icon {
    animation: success-pop 350ms cubic-bezier(0.22, 1, 0.36, 1) both;
  }

  @keyframes success-pop {
    0% {
      opacity: 0;
      transform: scale(0.5);
    }
    60% {
      transform: scale(1.15);
    }
    100% {
      opacity: 1;
      transform: scale(1);
    }
  }

  .feedback-option {
    display: inline-flex;
    align-items: center;
    gap: 0.375rem;
    padding: 0.5rem 1.25rem;
    border-radius: 0.75rem;
    border: 1px solid transparent;
    background: var(--btn-regular-bg);
    color: var(--btn-content);
    font-size: 0.875rem;
    font-weight: 500;
    cursor: pointer;
    transition: all 150ms ease;
    user-select: none;
  }
  .feedback-option:hover:not(:disabled) {
    background: var(--btn-regular-bg-hover);
    border-color: var(--primary);
    color: var(--primary);
  }
  .feedback-option:active:not(:disabled) {
    background: var(--btn-regular-bg-active);
    transform: scale(0.97);
  }
  .feedback-option:disabled {
    cursor: default;
  }
  .feedback-option:focus-visible {
    outline: 2px solid var(--primary);
    outline-offset: 2px;
  }
  .feedback-option--disabled {
    opacity: 0.5;
  }
  .feedback-option--active {
    background: var(--primary);
    color: white;
    border-color: var(--primary);
  }
</style>
