<template>
    <div class="h-screen w-64 bg-gray-800 text-white flex flex-col">
    <nav class="flex-1 mt-4">
      <a
        href="#"
        class="block px-4 py-2 hover:bg-gray-700 transition duration-150"
      >
        🏠 Home
      </a>
      <a
        href="#"
        class="block px-4 py-2 hover:bg-gray-700 transition duration-150"
      >
        📊 Dashboard
      </a>
      <a
        href="#"
        class="block px-4 py-2 hover:bg-gray-700 transition duration-150"
      >
        ⚙️ Settings
      </a>
      <a
        href="#"
        class="block px-4 py-2 hover:bg-gray-700 transition duration-150"
      >
        ❓ Help
      </a>
    </nav>
    <div class="p-4 border-t border-gray-700 text-sm">
      © 2025 MyApp
    </div>
  </div>
  <div class="flex h-screen bg-gray-100">
    <!-- Sidebar -->
    <aside class="w-64 bg-white shadow-md hidden md:block">
      <div class="p-4 text-2xl font-bold text-blue-600">My Dashboard</div>
      <nav class="mt-6">
        <a href="#" class="block px-4 py-2 text-gray-700 hover:bg-blue-100 rounded-md">🏠 Home</a>
        <a href="#" class="block px-4 py-2 text-gray-700 hover:bg-blue-100 rounded-md">📊 Analytics</a>
        <a href="#" class="block px-4 py-2 text-gray-700 hover:bg-blue-100 rounded-md">⚙️ Settings</a>
      </nav>
    </aside>

    <!-- Main content -->
    <div class="flex-1 flex flex-col">
      <!-- Top bar -->
      <header class="flex justify-between items-center bg-white shadow p-4">
        <h1 class="text-xl font-semibold">Dashboard</h1>
        <div class="flex items-center gap-4">
          <input
            type="text"
            placeholder="Search..."
            class="border rounded-md px-3 py-1 focus:outline-none focus:ring-2 focus:ring-blue-500"
          />
          <button class="bg-blue-600 text-white px-3 py-1 rounded-lg hover:bg-blue-700">Logout</button>
        </div>
      </header>

      <!-- Dashboard content -->
      <main class="p-6 grid gap-6 md:grid-cols-3">
        <div class="bg-white p-6 rounded-2xl shadow">
          <h2 class="text-lg font-semibold mb-2">Total Users</h2>
          <p class="text-3xl font-bold text-blue-600">1,240</p>
        </div>

        <div class="bg-white p-6 rounded-2xl shadow">
          <h2 class="text-lg font-semibold mb-2">Revenue</h2>
          <p class="text-3xl font-bold text-green-600">$12,430</p>
        </div>

        <div class="bg-white p-6 rounded-2xl shadow">
          <h2 class="text-lg font-semibold mb-2">Active Projects</h2>
          <p class="text-3xl font-bold text-purple-600">8</p>
        </div>

        <div class="col-span-full bg-white p-6 rounded-2xl shadow">
          <h2 class="text-lg font-semibold mb-4">Recent Activity</h2>
          <ul class="space-y-2 text-gray-700">
            <li>✔️ User <b>Alice</b> created a new project.</li>
            <li>🔄 System update completed successfully.</li>
            <li>💬 New feedback received from <b>Bob</b>.</li>
          </ul>
        </div>
        <div>Lorem, ipsum dolor sit amet consectetur adipisicing elit. Laboriosam neque iste non atque saepe eveniet numquam vitae maxime, dolores corrupti, excepturi officia at ad suscipit hic sapiente. Eos, temporibus facilis.</div>
      </main>
    </div>
  </div>
</template>

<script setup>
// no script needed for this static dashboard
</script>

<style>
/* Optional: smooth animation */
* {
  transition: all 0.2s ease;
}
</style>
