<script setup lang="ts">
import { ref } from "vue";

const count = ref(0);
</script>

<template>
  <div
    class="min-h-screen bg-gradient-to-br from-indigo-50 to-purple-100 p-6 dark:from-gray-900 dark:to-gray-800"
  >
    <!-- 容器 -->
    <div class="mx-auto max-w-4xl">
      <!-- 标题区 -->
      <header class="mb-10 text-center">
        <h1
          class="text-4xl font-extrabold tracking-tight text-indigo-700 drop-shadow-sm sm:text-5xl dark:text-indigo-300"
        >
          Tailwind CSS 示例
        </h1>

        <p class="mt-3 text-lg text-gray-600 dark:text-gray-300">
          在
          <code
            class="rounded bg-white px-1.5 py-0.5 font-mono text-sm text-pink-600 shadow-sm dark:bg-gray-800"
            >App.vue</code
          >
          里随便玩玩
        </p>
      </header>

      <!-- 按钮与交互 -->
      <section
        class="mb-8 rounded-2xl bg-white p-6 shadow-lg ring-1 ring-gray-100 dark:bg-gray-800 dark:ring-gray-700"
      >
        <h2 class="mb-4 text-2xl font-bold text-gray-800 dark:text-gray-100">按钮 & 状态</h2>
        <div class="flex flex-wrap items-center gap-4">
          <button
            class="rounded-lg bg-indigo-600 px-5 py-2.5 font-semibold text-white shadow-md transition hover:-translate-y-0.5 hover:bg-indigo-700 hover:shadow-xl focus:ring-2 focus:ring-indigo-400 focus:outline-none active:scale-95"
            @click="count++"
          >
            点我: {{ count }}
          </button>

          <button
            class="rounded-full border-2 border-emerald-500 bg-transparent px-5 py-2 font-medium text-emerald-600 transition hover:bg-emerald-50 hover:text-emerald-700 dark:text-emerald-400 dark:hover:bg-gray-700"
          >
            幽灵按钮
          </button>

          <button
            class="cursor-not-allowed rounded-lg bg-gray-300 px-5 py-2.5 font-semibold text-gray-500"
            disabled
          >
            禁用状态
          </button>
        </div>
      </section>

      <!-- 卡片网格 -->
      <section class="mb-8">
        <h2 class="mb-4 text-2xl font-bold text-gray-800 dark:text-gray-100">卡片网格</h2>
        <div class="grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
          <article
            v-for="i in 3"
            :key="i"
            class="group overflow-hidden rounded-2xl bg-white shadow transition hover:-translate-y-1 hover:shadow-2xl dark:bg-gray-800"
          >
            <div class="h-32 bg-gradient-to-r from-pink-400 to-rose-500"></div>
            <div class="p-5">
              <h3
                class="text-lg font-bold text-gray-900 group-hover:text-rose-600 dark:text-gray-100 dark:group-hover:text-rose-400"
              >
                卡片标题 {{ i }}
              </h3>
              <p class="mt-2 text-sm leading-relaxed text-gray-500 dark:text-gray-400">
                这是一个使用 Tailwind 网格、圆角、阴影和渐变背景的示例卡片。
              </p>
            </div>
          </article>
        </div>
      </section>

      <!-- Flex 布局与徽章 -->
      <section class="mb-8 rounded-2xl bg-white p-6 shadow-lg dark:bg-gray-800">
        <h2 class="mb-4 text-2xl font-bold text-gray-800 dark:text-gray-100">Flex 布局 & 徽章</h2>
        <div class="flex flex-wrap items-center justify-between gap-4">
          <div class="flex items-center gap-3">
            <div
              class="flex h-12 w-12 items-center justify-center rounded-full bg-indigo-100 text-xl font-bold text-indigo-600 dark:bg-indigo-900 dark:text-indigo-300"
            >
              A
            </div>
            <div>
              <p class="font-semibold text-gray-900 dark:text-gray-100">用户头像</p>
              <p class="text-sm text-gray-500 dark:text-gray-400">在线</p>
            </div>
          </div>

          <div class="flex flex-wrap gap-2">
            <span
              class="rounded-full bg-blue-100 px-3 py-1 text-xs font-medium text-blue-700 dark:bg-blue-900 dark:text-blue-300"
              >Vue</span
            >
            <span
              class="rounded-full bg-teal-100 px-3 py-1 text-xs font-medium text-teal-700 dark:bg-teal-900 dark:text-teal-300"
              >Tailwind</span
            >
            <span
              class="rounded-full bg-amber-100 px-3 py-1 text-xs font-medium text-amber-700 dark:bg-amber-900 dark:text-amber-300"
              >TypeScript</span
            >
          </div>
        </div>
      </section>

      <!-- 表单 -->
      <section class="rounded-2xl bg-white p-6 shadow-lg dark:bg-gray-800">
        <h2 class="mb-4 text-2xl font-bold text-gray-800 dark:text-gray-100">表单示例</h2>
        <form class="space-y-4" @submit.prevent>
          <div>
            <label class="mb-1 block text-sm font-medium text-gray-700 dark:text-gray-300"
              >邮箱</label
            >
            <input
              type="email"
              placeholder="you@example.com"
              class="w-full rounded-lg border border-gray-300 px-4 py-2 text-gray-900 placeholder-gray-400 transition focus:border-indigo-500 focus:ring-2 focus:ring-indigo-200 focus:outline-none dark:border-gray-600 dark:bg-gray-700 dark:text-white dark:placeholder-gray-500"
            />
          </div>
          <button
            type="submit"
            class="w-full rounded-lg bg-gray-900 py-2.5 font-semibold text-white transition hover:bg-gray-800 dark:bg-white dark:text-gray-900 dark:hover:bg-gray-100"
          >
            提交
          </button>
        </form>
      </section>

      <!-- 页脚 -->
      <footer class="mt-10 text-center text-sm text-gray-500 dark:text-gray-400">
        Visit
        <a
          href="https://vuejs.org/"
          target="_blank"
          rel="noopener"
          class="font-medium text-indigo-600 underline decoration-indigo-300 underline-offset-4 hover:text-indigo-800 hover:decoration-indigo-500 dark:text-indigo-400"
        >
          vuejs.org
        </a>
        to read the documentation
      </footer>
    </div>
  </div>
</template>

<style scoped>
/* 只在需要写自定义 CSS 时使用，其余全部交给 Tailwind */
</style>
