<script setup>
import { ref } from 'vue'
import logoColor from './assets/google-logo.png'
import logoWhite from './assets/google-logo-white.png'

// ref makes the variable reactive, need .value in the script
const searchText = ref('')
const isDark = ref(false)
const showSettings = ref(false)

function toggleSettings() {
  showSettings.value = !showSettings.value
}

function toggleTheme() {
  isDark.value = !isDark.value
  showSettings.value = false   // close the menu after
}
</script>

<template>
  <!-- dark class gets added when isDark is true -->
  <div class="page" :class="{ dark: isDark }">
    <!-- Top bar -->
    <header class="top-bar">
      <a href="https://mail.google.com" class="top-link">Gmail</a>
      <a href="https://www.google.com/imghp" class="top-link">Images</a>

      <button class="icon-button" title="Google apps">
        <svg class="apps-icon" viewBox="0 0 24 24">
          <circle cx="6" cy="6" r="2" />
          <circle cx="12" cy="6" r="2" />
          <circle cx="18" cy="6" r="2" />
          <circle cx="6" cy="12" r="2" />
          <circle cx="12" cy="12" r="2" />
          <circle cx="18" cy="12" r="2" />
          <circle cx="6" cy="18" r="2" />
          <circle cx="12" cy="18" r="2" />
          <circle cx="18" cy="18" r="2" />
        </svg>
      </button>

      <button class="profile-button" title="Google Account">
        <svg viewBox="0 0 24 24">
          <path d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z" />
        </svg>
      </button>
    </header>

    <!-- Logo and search -->
    <main class="main">
      <img class="logo" :src="isDark ? logoWhite : logoColor" alt="Google" />

      <form class="search-form" @submit.prevent>
        <div class="search-bar">
          <svg class="search-icon" viewBox="0 0 24 24">
            <path d="M15.5 14h-.79l-.28-.27A6.471 6.471 0 0 0 16 9.5 6.5 6.5 0 1 0 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z" />
          </svg>

          <input
            class="search-input"
            type="text"
            v-model="searchText"
            title="Search"
            aria-label="Search"
            autocomplete="off"
          />

          <button type="button" class="search-tool" title="Search by voice">
            <svg viewBox="0 -960 960 960">
              <path d="M480-400q-50 0-85-35t-35-85v-240q0-50 35-85t85-35q50 0 85 35t35 85v240q0 50-35 85t-85 35Zm-40 280v-123q-104-14-172-93t-68-184h80q0 83 58.5 141.5T480-320q83 0 141.5-58.5T680-520h80q0 105-68 184t-172 93v123h-80Z" />
            </svg>
          </button>

          <button type="button" class="search-tool" title="Search by image">
            <svg viewBox="0 -960 960 960">
              <path d="M480-320q-50 0-85-35t-35-85q0-50 35-85t85-35q50 0 85 35t35 85q0 50-35 85t-85 35Zm240 160q-33 0-56.5-23.5T640-240q0-33 23.5-56.5T720-320q33 0 56.5 23.5T800-240q0 33-23.5 56.5T720-160Zm-440 40q-66 0-113-47t-47-113v-80h80v80q0 33 23.5 56.5T280-200h200v80H280Zm480-320v-160q0-33-23.5-56.5T680-680H280q-33 0-56.5 23.5T200-600v120h-80v-120q0-66 47-113t113-47h80l40-80h160l40 80h80q66 0 113 47t47 113v160h-80Z" />
            </svg>
          </button>
        </div>

        <div class="buttons">
          <button type="submit" class="search-button">Google Search</button>
          <button type="button" class="search-button">I'm Feeling Lucky</button>
        </div>
      </form>

      <p class="languages">
        Google offered in:
        <a href="https://www.google.com/setprefs?hl=es">Español</a>
      </p>
    </main>

    <!-- Footer -->
    <footer class="footer">
      <div class="footer-country">United States</div>

      <div class="footer-links">
        <div class="footer-group">
          <a href="https://ads.google.com">Advertising</a>
          <a href="https://www.google.com/services/">Business</a>
          <a href="https://www.google.com/search/howsearchworks/">How Search works</a>
        </div>

        <div class="footer-group">
          <a href="https://policies.google.com/privacy">Privacy</a>
          <a href="https://policies.google.com/terms">Terms</a>

          <div class="settings-wrapper">
            <a href="#" @click.prevent="toggleSettings">Settings</a>

            <div class="settings-menu" v-if="showSettings">
              <button class="settings-item" @click="toggleTheme">
                Dark theme: {{ isDark ? 'On' : 'Off' }}
              </button>
            </div>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
