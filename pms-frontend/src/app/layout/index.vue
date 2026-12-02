<!-- src/app/layout/MainLayout.vue -->
<script lang="ts" setup>
  import { computed, onMounted, ref, onBeforeUnmount } from "vue";
  import NavBar from "@/app/layout/navbar/index.vue";
  import MenuComponent from "@/app/layout/menu/index.vue";
  import { Settings } from "lucide-vue-next";
  import CustomizerDrawer from "@/app/layout/navbar/customizer/Drawer.vue";
  import { useLayoutStore } from "@/store/layout";

  const customizerDrawer = ref(false);
  const layoutStore = useLayoutStore();
  const mainOffsetClass = computed(() => layoutStore.isSidebarCollapsed ? "md:ml-16" : "md:ml-72");

  onMounted(() => {
    document.body.className = "text-base bg-slate-50 text-slate-900 font-sans antialiased";
    document.addEventListener("scroll", windowScroll);
  });

  const windowScroll = () => {
    const navbar = document.getElementById("page-topbar");
    if (navbar) {
      if (
        document.body.scrollTop >= 10 ||
        document.documentElement.scrollTop >= 10
      ) {
        navbar.classList.add("is-sticky");
      } else {
        navbar.classList.remove("is-sticky");
      }
    }
  };

  onBeforeUnmount(() => {
    document.removeEventListener("scroll", windowScroll);
  });
</script>

<template>
  <div class="min-h-screen bg-slate-50 dark:bg-slate-900 transition-colors duration-200">
    <NavBar />
    <MenuComponent />

    <main :class="['pt-16 transition-all duration-300 ease-in-out min-h-screen min-w-0 max-w-full overflow-x-hidden', mainOffsetClass]">
      <div class="admin-content-shell px-4 py-6 mx-auto w-full max-w-[1400px] min-w-0">
        <slot />
      </div>
    </main>
    
    <!-- Settings Button (Optional) -->
    <div class="fixed bottom-6 ltr:right-6 rtl:left-6 z-50 hidden md:block">
      <button
        @click="customizerDrawer = true"
        class="w-12 h-12 rounded-full bg-white dark:bg-slate-800 shadow-lg border border-slate-200 dark:border-slate-700 flex items-center justify-center hover:shadow-xl transition-all duration-200 hover:scale-110"
      >
        <Settings class="w-5 h-5 text-slate-600 dark:text-slate-400" />
      </button>
    </div>

    <!-- Customizer Drawer -->
    <TDrawer v-model="customizerDrawer" width="md:w-96">
      <template #title>
        <div class="flex flex-col">
          <h5 class="text-lg font-semibold text-slate-900 dark:text-slate-100">
            Theme Customizer
          </h5>
          <p class="text-sm text-slate-600 dark:text-slate-400 mt-1">
            Customize your workspace appearance
          </p>
        </div>
      </template>
      <template #content>
        <CustomizerDrawer v-if="customizerDrawer" />
      </template>
    </TDrawer>
  </div>
</template>

<style scoped>
.admin-content-shell {
  overflow-x: clip;
}

@supports not (overflow: clip) {
  .admin-content-shell {
    overflow-x: hidden;
  }
}

/* GitHub-inspired smooth scrolling */
html {
  scroll-behavior: smooth;
}

/* Custom scrollbar styling */
::-webkit-scrollbar {
  width: 8px;
  height: 8px;
}

::-webkit-scrollbar-track {
  background: transparent;
}

::-webkit-scrollbar-thumb {
  background: rgba(148, 163, 184, 0.3);
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: rgba(148, 163, 184, 0.5);
}

.dark ::-webkit-scrollbar-thumb {
  background: rgba(148, 163, 184, 0.2);
}

.dark ::-webkit-scrollbar-thumb:hover {
  background: rgba(148, 163, 184, 0.4);
}
</style>
