<script setup lang="ts">
// 示例组件：开发项目请删除整个 src/components/showcase/ 目录
import { ref, watch } from "vue";

const themes = [
  "light",
  "dark",
  "cupcake",
  "bumblebee",
  "emerald",
  "corporate",
  "synthwave",
  "retro",
  "cyberpunk",
  "valentine",
  "halloween",
  "garden",
  "forest",
  "aqua",
  "lofi",
  "pastel",
  "fantasy",
  "wireframe",
  "black",
  "luxury",
  "dracula",
  "cmyk",
  "autumn",
  "business",
  "acid",
  "lemonade",
  "night",
  "coffee",
  "winter",
  "dim",
  "nord",
  "sunset",
  "caramellatte",
  "abyss",
  "silk",
];

const currentTheme = ref("light");

watch(currentTheme, (theme) => {
  document.documentElement.setAttribute("data-theme", theme);
});
</script>

<template>
  <div class="bg-base-200 min-h-screen">
    <!-- Navbar -->
    <nav class="navbar bg-base-100 shadow">
      <div class="flex-1">
        <a class="btn btn-ghost text-xl">DaisyUI Case</a>
      </div>
      <div class="flex-none">
        <select v-model="currentTheme" class="select select-bordered select-sm">
          <option v-for="theme in themes" :key="theme" :value="theme">{{ theme }}</option>
        </select>
      </div>
    </nav>

    <main class="mx-auto max-w-5xl space-y-8 p-6">
      <!-- Hero -->
      <div class="hero rounded-box bg-base-100 shadow">
        <div class="hero-content text-center">
          <div class="max-w-md">
            <h1 class="text-5xl font-bold">DaisyUI 5</h1>
            <p class="py-6">The most popular component library for Tailwind CSS.</p>
            <div class="flex justify-center gap-2">
              <button class="btn btn-primary">Get Started</button>
              <button class="btn btn-ghost">Learn More</button>
            </div>
          </div>
        </div>
      </div>

      <!-- Stats -->
      <div class="stats stats-vertical lg:stats-horizontal w-full shadow">
        <div class="stat">
          <div class="stat-title">Downloads</div>
          <div class="stat-value">31K</div>
          <div class="stat-desc">Jan 1st - Feb 1st</div>
        </div>
        <div class="stat">
          <div class="stat-title">Users</div>
          <div class="stat-value text-primary">4,200</div>
          <div class="stat-desc text-primary">↗︎ 400 (22%)</div>
        </div>
        <div class="stat">
          <div class="stat-title">Tasks</div>
          <div class="stat-value text-secondary">1,200</div>
          <div class="stat-desc text-secondary">↘︎ 90 (14%)</div>
        </div>
      </div>

      <!-- Buttons -->
      <div class="card bg-base-100 shadow">
        <div class="card-body">
          <h2 class="card-title">Buttons</h2>
          <div class="flex flex-wrap gap-2">
            <button class="btn btn-primary">Primary</button>
            <button class="btn btn-secondary">Secondary</button>
            <button class="btn btn-accent">Accent</button>
            <button class="btn btn-neutral">Neutral</button>
            <button class="btn btn-ghost">Ghost</button>
            <button class="btn btn-link">Link</button>
          </div>
        </div>
      </div>

      <!-- Alerts -->
      <div class="card bg-base-100 shadow">
        <div class="card-body">
          <h2 class="card-title">Alerts</h2>
          <div class="space-y-2">
            <div role="alert" class="alert alert-info">
              <span>An information alert.</span>
            </div>
            <div role="alert" class="alert alert-success">
              <span>A success alert.</span>
            </div>
            <div role="alert" class="alert alert-warning">
              <span>A warning alert.</span>
            </div>
            <div role="alert" class="alert alert-error">
              <span>An error alert.</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Cards -->
      <div class="card bg-base-100 shadow">
        <div class="card-body">
          <h2 class="card-title">Cards</h2>
          <div class="grid gap-4 md:grid-cols-2">
            <div class="card bg-base-200">
              <figure>
                <img
                  src="https://picsum.photos/seed/daisy1/400/250"
                  alt="Example"
                  class="h-48 w-full object-cover"
                />
              </figure>
              <div class="card-body">
                <h3 class="card-title">With Image</h3>
                <p>A card with an image, title, content and action buttons.</p>
                <div class="card-actions justify-end">
                  <button class="btn btn-primary btn-sm">Buy Now</button>
                </div>
              </div>
            </div>

            <div class="card bg-base-200">
              <div class="card-body">
                <h3 class="card-title">Simple Card</h3>
                <p class="text-base-content/70">
                  A card without an image. Just title, content and actions.
                </p>
                <div class="card-actions justify-end">
                  <button class="btn btn-outline btn-sm">Cancel</button>
                  <button class="btn btn-secondary btn-sm">Confirm</button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Badges & Form -->
      <div class="grid gap-4 md:grid-cols-2">
        <div class="card bg-base-100 shadow">
          <div class="card-body">
            <h2 class="card-title">Badges</h2>
            <div class="flex flex-wrap gap-2">
              <span class="badge badge-primary">primary</span>
              <span class="badge badge-secondary">secondary</span>
              <span class="badge badge-accent">accent</span>
              <span class="badge badge-outline">outline</span>
              <span class="badge badge-ghost">ghost</span>
            </div>
          </div>
        </div>

        <div class="card bg-base-100 shadow">
          <div class="card-body">
            <h2 class="card-title">Form</h2>
            <form class="space-y-3" @submit.prevent>
              <input type="text" placeholder="Type here" class="input input-bordered w-full" />
              <div class="flex items-center gap-3">
                <input type="checkbox" class="toggle toggle-primary" checked />
                <span class="label-text">Enable feature</span>
              </div>
              <button class="btn btn-primary w-full">Submit</button>
            </form>
          </div>
        </div>
      </div>
    </main>

    <footer class="footer footer-center bg-base-300 text-base-content mt-8 p-6">
      <aside>
        <p>Built with Vue 3 + daisyUI 5</p>
      </aside>
    </footer>
  </div>
</template>

<style scoped>
/* 开发项目请删除此文件 */
</style>
