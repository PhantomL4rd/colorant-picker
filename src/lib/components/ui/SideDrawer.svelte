<script lang="ts">
import {
  FileText,
  Heart,
  Home,
  Info,
  Layers,
  Menu,
  MessageCircle,
  Sparkles,
  VenetianMask,
  X,
} from '@lucide/svelte';
import { t } from '#lib/translations/index.js';
import { resolve } from '$app/paths';
import { page } from '$app/state';

let isOpen = $state(false);

const currentPath = $derived(page.url.pathname);
const showcasePath = resolve('showcase');
const favoritesPath = resolve('favorites');
const kasanePath = resolve('kasane');
const aboutPath = resolve('about');

const isShowcase = $derived(currentPath === showcasePath);
const isFavorites = $derived(
  currentPath === favoritesPath || currentPath.startsWith(`${favoritesPath}/`)
);
const isKasane = $derived(currentPath === kasanePath);
const isAbout = $derived(currentPath === aboutPath);

function open() {
  isOpen = true;
}

function close() {
  isOpen = false;
}

function handleKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape') {
    close();
  }
}

function handleBackdropClick() {
  close();
}
</script>

<svelte:window onkeydown={handleKeydown}></svelte:window>

<!-- Trigger Button -->
<button
  onclick={open}
  class="p-2 rounded-md hover:bg-primary-foreground/10 transition-colors"
  aria-label={$t('common.aria.openMenu')}
>
  <Menu class="size-6" />
</button>

<!-- Backdrop -->
{#if isOpen}
  <div
    class="fixed inset-0 z-50 bg-black/50 transition-opacity duration-300"
    class:opacity-100={isOpen}
    class:opacity-0={!isOpen}
    onclick={handleBackdropClick}
    onkeydown={(e) => e.key === 'Enter' && handleBackdropClick()}
    role="button"
    tabindex="-1"
    aria-label={$t('common.aria.closeMenu')}
  ></div>
{/if}

<!-- Drawer -->
<div
  class="fixed top-0 right-0 z-50 h-full w-64 overflow-y-auto bg-card/90 text-card-foreground shadow-xl transition-transform duration-300 ease-out"
  class:translate-x-0={isOpen}
  class:translate-x-full={!isOpen}
  role="dialog"
  aria-modal="true"
  aria-label={$t('common.aria.openMenu')}
>
  <!-- Header -->
  <div class="flex items-center justify-between p-4 border-b border-border">
    <span class="font-bold">{$t('common.nav.menu')}</span>
    <button
      onclick={close}
      class="p-2 rounded-md hover:bg-accent transition-colors"
      aria-label={$t('common.aria.closeMenu')}
    >
      <X class="size-5" />
    </button>
  </div>

  <!-- Menu Items -->
  <nav class="p-2">
    <!-- おすすめ -->
    <a
      href={showcasePath}
      onclick={close}
      class="flex items-center gap-3 rounded-md px-3 py-3 text-sm transition-colors {isShowcase
        ? 'bg-primary text-primary-foreground'
        : 'hover:bg-accent'}"
    >
      <Sparkles class="size-5" />
      {$t('common.nav.showcase')}
    </a>

    <!-- スキ！ -->
    <a
      href={favoritesPath}
      onclick={close}
      class="flex items-center gap-3 rounded-md px-3 py-3 text-sm transition-colors {isFavorites
        ? 'bg-primary text-primary-foreground'
        : 'hover:bg-accent'}"
    >
      <Heart class="size-5" />
      {$t('common.nav.favorites')}
    </a>

    <!-- かさね色目 -->
    <a
      href={kasanePath}
      onclick={close}
      class="flex items-center gap-3 rounded-md px-3 py-3 text-sm transition-colors {isKasane
        ? 'bg-primary text-primary-foreground'
        : 'hover:bg-accent'}"
    >
      <Layers class="size-5" />
      {$t('common.nav.kasane')}
    </a>

    <!-- このサイトについて -->
    <a
      href={aboutPath}
      onclick={close}
      class="flex items-center gap-3 rounded-md px-3 py-3 text-sm transition-colors {isAbout
        ? 'bg-primary text-primary-foreground'
        : 'hover:bg-accent'}"
    >
      <Info class="size-5" />
      {$t('common.nav.about')}
    </a>

    <p class="px-3 py-2 text-xs text-muted-foreground mt-2 border-t border-border pt-2">
      {$t('common.nav.links')}
    </p>

    <!-- ホーム -->
    <a
      href="https://pl4rd.com/"
      target="_blank"
      rel="noopener noreferrer"
      onclick={close}
      class="flex items-center gap-3 rounded-md px-3 py-3 text-sm hover:bg-accent transition-colors"
    >
      <Home class="size-5" />
      {$t('common.externalLinks.home')}
    </a>

    <a
      href="https://pl4rd.com/terms"
      target="_blank"
      rel="noopener noreferrer"
      onclick={close}
      class="flex items-center gap-3 rounded-md px-3 py-3 text-sm hover:bg-accent transition-colors"
    >
      <FileText class="size-5" />
      {$t('common.externalLinks.terms')}
    </a>

    <!-- プライバシーポリシー -->
    <a
      href="https://pl4rd.com/privacy"
      target="_blank"
      rel="noopener noreferrer"
      onclick={close}
      class="flex items-center gap-3 rounded-md px-3 py-3 text-sm hover:bg-accent transition-colors"
    >
      <VenetianMask class="size-5" />
      {$t('common.externalLinks.privacy')}
    </a>

    <!-- 要望・感想 -->
    <a
      href="https://contact.pl4rd.com/?service=colorant-picker"
      target="_blank"
      rel="noopener noreferrer"
      onclick={close}
      class="flex items-center gap-3 rounded-md px-3 py-3 text-sm hover:bg-accent transition-colors"
    >
      <MessageCircle class="size-5" />
      {$t('common.feedback.label')}
    </a>
  </nav>
</div>

<style>
  /* Drawer slide animation */
  .translate-x-full {
    transform: translateX(100%);
  }

  .translate-x-0 {
    transform: translateX(0);
  }
</style>
