<template>
  <div class="border border-red-600 rounded-md bg-red-50 p-4 my-5 mx-5 h-full" v-if="$store.appLoadingError">
    <div class="flex">
      <div class="ml-3">
        <p class="text-sm text-red-700">
          {{ $store.appLoadingError }}
        </p>
      </div>
    </div>
  </div>


  <div class="flex z-[100] w-full fixed items-center bg-red-600">
    <p class="text-xs sm:text-base text-center w-full text-white">
        markdown.ninja is shutting down on <strong class="font-semibold">2027-03-01</strong>.
        <strong class="font-semibold underline"><a href="https://docs.markdown.ninja">Learn more here</a></strong>
    </p>
  </div>

  <div class="h-full" v-if="!$store.appLoadingError">
    <Navbar :show-sidebar-button="showSidebar" @sidebar-button-clicked="openSidebar()" />
    <Sidebar v-if="showSidebar"  ref="sidebar" >
      <SidebarContent />
    </Sidebar>

    <main class="mt-16 h-full">
      <div :class="['h-full', showSidebar ? 'sm:ml-64 px-4': '']">
        <RouterView />
      </div>
    </main>

    <Footer v-if="showFooter" />
  </div>
</template>

<script lang="ts" setup>
import { useStore } from '@/app/store';
// import Sidenav from '@/ui/components/mdninja/sidenav.vue';
import Sidebar from '@/ui/components/mdninja/sidebar.vue';
import Navbar from '@/ui/components/mdninja/navbar.vue';
import { computed, onBeforeMount, ref, useTemplateRef, watch, type Ref } from 'vue';
import { useRoute } from 'vue-router';
import Footer from '@/ui/components/mdninja/footer.vue';
import type { Organization } from '@/api/model';
import SidebarContent from './components/mdninja/sidebar_content.vue';

// props

// events

// composables
const $store = useStore();
const $route = useRoute();

// lifecycle
onBeforeMount(() => {
  setShowSidebar();
  checkPaymentDueForOrganization();
});

// variables
let showSidebar = ref(false);
let organizationPaymentDue: Ref<Organization | null> = ref(null);
  const sidebar = useTemplateRef('sidebar');

// computed
const showFooter = computed(() => {
  return $route.path === '/'
    || $route.path === '/pricing' || $route.path === '/privacy' || $route.path === '/terms'
    || $route.path === '/about' || $route.path === '/contact'
});


// watch
watch($route, () => setShowSidebar(), { deep: true });
watch(() => $store.organizations, () => checkPaymentDueForOrganization(), { deep: true });

// functions
function setShowSidebar() {
  if (($route.path.startsWith('/websites/') && $route.path !== '/websites/new')
    || $route.path.startsWith('/organizations')
    || $route.params.organization_id
    || $route.path.startsWith('/admin')
  ) {
      showSidebar.value = true;
  } else {
    showSidebar.value = false;
  }
}

function checkPaymentDueForOrganization(){
  for (let org of $store.organizations) {
    if (org.payment_due) {
      organizationPaymentDue.value = org;
      return;
    }
  }

  organizationPaymentDue.value = null;
}

function openSidebar() {
  sidebar.value?.open();
}
</script>
