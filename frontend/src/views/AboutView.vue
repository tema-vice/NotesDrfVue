<template>
  <main class="min-h-screen bg-gray-50 px-6 py-12 dark:bg-gray-900">
    <div class="mx-auto max-w-6xl">
      <!-- Header -->
      <section class="mb-12 text-center">

        <h1 class="mb-6 text-4xl font-bold text-gray-900 dark:text-white md:text-5xl">
          Notes App
        </h1>

        <p class="mx-auto max-w-3xl text-lg leading-relaxed text-gray-600 dark:text-gray-300">
          Notes App — это демонстрационное SPA-приложение для создания, просмотра,
          редактирования и удаления заметок. Проект построен на раздельной
          архитектуре: backend отвечает за данные и API, а frontend — за
          пользовательский интерфейс.
        </p>
      </section>

      <!-- Main description cards -->
      <section class="mb-12 grid gap-6 md:grid-cols-3">
        <article class="rounded-2xl bg-white p-6 shadow-md dark:bg-gray-800">
          <div class="mb-4 flex h-12 w-12 items-center justify-center rounded-xl bg-blue-100 text-blue-600 dark:bg-blue-900 dark:text-blue-300">
            <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />
            </svg>
          </div>

          <h2 class="mb-3 text-xl font-bold text-gray-900 dark:text-white">
            Управление заметками
          </h2>

          <p class="text-gray-600 dark:text-gray-300">
            Приложение позволяет создавать заметки, открывать их подробнее,
            редактировать содержимое и удалять ненужные записи.
          </p>
        </article>

        <article class="rounded-2xl bg-white p-6 shadow-md dark:bg-gray-800">
          <div class="mb-4 flex h-12 w-12 items-center justify-center rounded-xl bg-green-100 text-green-600 dark:bg-green-900 dark:text-green-300">
            <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 7h16M4 12h16M4 17h16" />
            </svg>
          </div>

          <h2 class="mb-3 text-xl font-bold text-gray-900 dark:text-white">
            REST API
          </h2>

          <p class="text-gray-600 dark:text-gray-300">
            Django REST Framework предоставляет API-эндпоинты, через которые
            frontend получает список заметок, отдельную заметку и отправляет
            изменения на сервер.
          </p>
        </article>

        <article class="rounded-2xl bg-white p-6 shadow-md dark:bg-gray-800">
          <div class="mb-4 flex h-12 w-12 items-center justify-center rounded-xl bg-purple-100 text-purple-600 dark:bg-purple-900 dark:text-purple-300">
            <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z" />
            </svg>
          </div>

          <h2 class="mb-3 text-xl font-bold text-gray-900 dark:text-white">
            SPA-интерфейс
          </h2>

          <p class="text-gray-600 dark:text-gray-300">
            Vue отвечает за маршруты, страницы, формы и состояние интерфейса.
            Переходы между страницами происходят без полной перезагрузки сайта.
          </p>
        </article>
      </section>

      <!-- Stack -->
      <section class="mb-12 rounded-2xl bg-white p-8 shadow-md dark:bg-gray-800">
        <h2 class="mb-6 text-2xl font-bold text-gray-900 dark:text-white">
          Используемый стек
        </h2>

        <div class="grid gap-6 md:grid-cols-2">
          <div>
            <h3 class="mb-4 text-lg font-semibold text-blue-600 dark:text-blue-400">
              Backend
            </h3>

            <ul class="space-y-3 text-gray-600 dark:text-gray-300">
              <li class="flex items-center gap-3">
                <span class="h-2 w-2 rounded-full bg-blue-500"></span>
                Python
              </li>
              <li class="flex items-center gap-3">
                <span class="h-2 w-2 rounded-full bg-blue-500"></span>
                Django
              </li>
              <li class="flex items-center gap-3">
                <span class="h-2 w-2 rounded-full bg-blue-500"></span>
                Django REST Framework
              </li>
              <li class="flex items-center gap-3">
                <span class="h-2 w-2 rounded-full bg-blue-500"></span>
                PostgreSQL / база данных проекта
              </li>
              <li class="flex items-center gap-3">
                <span class="h-2 w-2 rounded-full bg-blue-500"></span>
                Serializers, API Views, CRUD-операции
              </li>
            </ul>
          </div>

          <div>
            <h3 class="mb-4 text-lg font-semibold text-green-600 dark:text-green-400">
              Frontend
            </h3>

            <ul class="space-y-3 text-gray-600 dark:text-gray-300">
              <li class="flex items-center gap-3">
                <span class="h-2 w-2 rounded-full bg-green-500"></span>
                Vue 3
              </li>
              <li class="flex items-center gap-3">
                <span class="h-2 w-2 rounded-full bg-green-500"></span>
                Vue Router
              </li>
              <li class="flex items-center gap-3">
                <span class="h-2 w-2 rounded-full bg-green-500"></span>
                Pinia
              </li>
              <li class="flex items-center gap-3">
                <span class="h-2 w-2 rounded-full bg-green-500"></span>
                Vite
              </li>
              <li class="flex items-center gap-3">
                <span class="h-2 w-2 rounded-full bg-green-500"></span>
                Tailwind CSS
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- How it works -->
      <section class="mb-12 rounded-2xl bg-white p-8 shadow-md dark:bg-gray-800">
        <h2 class="mb-6 text-2xl font-bold text-gray-900 dark:text-white">
          Как работает приложение
        </h2>

        <div class="space-y-6">
          <div class="flex gap-4">
            <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-blue-600 font-bold text-white">
              1
            </div>
            <div>
              <h3 class="mb-1 text-lg font-semibold text-gray-900 dark:text-white">
                Пользователь открывает страницу во Vue
              </h3>
              <p class="text-gray-600 dark:text-gray-300">
                Например, адрес <code class="rounded bg-gray-100 px-2 py-1 dark:bg-gray-700">/notes/2</code>
                обрабатывается Vue Router. Он открывает страницу просмотра заметки.
              </p>
            </div>
          </div>

          <div class="flex gap-4">
            <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-blue-600 font-bold text-white">
              2
            </div>
            <div>
              <h3 class="mb-1 text-lg font-semibold text-gray-900 dark:text-white">
                Frontend отправляет HTTP-запрос к API
              </h3>
              <p class="text-gray-600 dark:text-gray-300">
                Компонент вызывает метод из <code class="rounded bg-gray-100 px-2 py-1 dark:bg-gray-700">api.js</code>,
                например <code class="rounded bg-gray-100 px-2 py-1 dark:bg-gray-700">GET /api/v1/notes/2</code>.
              </p>
            </div>
          </div>

          <div class="flex gap-4">
            <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-blue-600 font-bold text-white">
              3
            </div>
            <div>
              <h3 class="mb-1 text-lg font-semibold text-gray-900 dark:text-white">
                Django REST Framework возвращает JSON
              </h3>
              <p class="text-gray-600 dark:text-gray-300">
                Backend получает запрос, обращается к базе данных, сериализует объект заметки
                и возвращает данные в формате JSON.
              </p>
            </div>
          </div>

          <div class="flex gap-4">
            <div class="flex h-10 w-10 shrink-0 items-center justify-center rounded-full bg-blue-600 font-bold text-white">
              4
            </div>
            <div>
              <h3 class="mb-1 text-lg font-semibold text-gray-900 dark:text-white">
                Vue отображает данные
              </h3>
              <p class="text-gray-600 dark:text-gray-300">
                Полученные данные сохраняются в состоянии приложения через Pinia
                и отображаются в компонентах интерфейса.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Architecture -->
      <section class="rounded-2xl bg-gray-900 p-6 text-white shadow-md sm:p-8">
        <h2 class="mb-6 text-2xl font-bold">
          Архитектура проекта
        </h2>

        <div class="grid gap-6 md:grid-cols-3">
          <div class="rounded-xl bg-gray-800 p-5">
            <p class="mb-2 text-sm font-semibold uppercase tracking-wide text-blue-400">
              Frontend
            </p>
            <p class="text-gray-300">
              Vue-приложение отвечает за страницы, маршруты, формы, кнопки и отображение данных.
            </p>
          </div>

          <div class="flex items-center justify-center text-3xl text-blue-400">
            <span class="md:hidden">↓</span>
            <span class="hidden md:inline">→</span>
          </div>

          <div class="rounded-xl bg-gray-800 p-5">
            <p class="mb-2 text-sm font-semibold uppercase tracking-wide text-green-400">
              Backend
            </p>
            <p class="text-gray-300">
              Django API обрабатывает запросы, выполняет CRUD-операции и возвращает JSON.
            </p>
          </div>
        </div>

        <div class="mt-6 rounded-xl bg-gray-800 p-5">
          <code class="block whitespace-pre-wrap break-words text-sm text-gray-300">
      Vue Router → Component → Pinia Store → api.js → Django REST API → Database
          </code>
        </div>
      </section>
    </div>
  </main>
</template>
