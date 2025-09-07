<!-- Header.vue -->
<template>
  <header id="header-user">
    <div class="header-orbit">
      <!-- White Frame -->
      <div class="white-frame">
        <div class="content-wrapper">
          <!-- Book Logo -->
          <div class="logo-orbit">
            <router-link to="/" class="book-logo">
              <span class="book-icon">📖</span>
              <span class="logo-text">Thư Viện</span>
            </router-link>
          </div>

          <!-- Navigation Sphere -->
          <div class="nav-sphere" :class="{ 'is-expanded': isNavExpanded }">
            <button class="sphere-toggle" @click="toggleNav">
              <i class="fa-solid fa-bars"></i>
            </button>

            <!-- Navigation Items -->
            <div class="nav-items">
              <router-link to="/" class="nav-planet" @click="toggleNav">
                <span class="planet-icon">🏠</span>
                <span class="planet-label">Trang chủ</span>
              </router-link>

              <router-link to="/library" class="nav-planet" @click="toggleNav">
                <span class="planet-icon">📚</span>
                <span class="planet-label">Thư viện</span>
              </router-link>

              <a href="#" class="nav-planet" @click.prevent="showContactInfo">
                <span class="planet-icon">📞</span>
                <span class="planet-label">Tư vấn</span>
              </a>

              <!-- User Planet -->
              <div class="user-planet" @click="toggleUserMenu">
                <span class="planet-icon">
                  <i class="fa-solid fa-user"></i>
                </span>
                <span class="planet-label">{{
                  isLoggedIn ? "Tài khoản" : "Khách"
                }}</span>

                <transition name="orbit">
                  <div class="user-satellite" v-show="isUserMenuOpen">
                    <template v-if="isLoggedIn">
                      <router-link
                        to="/readerInformation"
                        class="satellite-item"
                      >
                        Thông tin độc giả
                      </router-link>
                      <router-link
                        to="/borrowBookHistory"
                        class="satellite-item"
                      >
                        Thông tin mượn sách
                      </router-link>
                      <button @click="logout" class="satellite-item logout-btn">
                        Đăng xuất
                      </button>
                    </template>
                    <template v-else>
                      <router-link to="/login" class="satellite-item">
                        Đăng nhập
                      </router-link>
                      <router-link to="/register" class="satellite-item">
                        Đăng ký
                      </router-link>
                    </template>
                  </div>
                </transition>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: "AppHeader",
  data() {
    return {
      isLoggedIn: false,
      isNavExpanded: false,
      isUserMenuOpen: false,
    };
  },
  methods: {
    logout() {
      localStorage.removeItem("User_token");
      localStorage.removeItem("MADOCGIA");
      this.isLoggedIn = false;
      this.showAlert("Bạn đã đăng xuất thành công", "success");
      this.$router.push({ name: "homepage" });
    },
    checkLoginStatus() {
      const token = localStorage.getItem("User_token");
      this.isLoggedIn = !!token;
    },
    showContactInfo() {
      const message =
        "Vui lòng liên hệ số điện thoại: 1900 6868 hoặc email: abc@gmail.com";
      this.showAlert(message, "info");
      this.isNavExpanded = false;
    },
    showAlert(message, type) {
      const icon = {
        success: "✅",
        error: "❌",
        info: "ℹ️",
      }[type];
      alert(`${icon} ${message}`);
    },
    toggleNav() {
      this.isNavExpanded = !this.isNavExpanded;
      this.isUserMenuOpen = false;
    },
    toggleUserMenu() {
      this.isUserMenuOpen = !this.isUserMenuOpen;
    },
  },
  mounted() {
    this.checkLoginStatus();
  },
  watch: {
    $route() {
      this.checkLoginStatus();
      this.isNavExpanded = false;
      this.isUserMenuOpen = false;
    },
  },
};
</script>

<style scoped>
.header-orbit {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
  background: transparent;
}

.white-frame {
  background: #ffffff;
  width: 100%; /* Full width to span both sides */
  padding: 10px 0; /* Adjusted padding */
  display: flex;
  justify-content: center;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  height: 60px;
}

.content-wrapper {
  max-width: 1200px; /* Centered content */
  width: 100%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 20px; /* Padding inside the content wrapper */
}

.logo-orbit {
  display: flex;
  align-items: center;
}

.book-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
}

.book-icon {
  font-size: 32px;
  transform: rotate(-10deg);
}

.logo-text {
  color: #2a5298;
  font-size: 24px;
  font-weight: bold;
  font-family: "Arial", sans-serif;
}

.page-flip {
  position: absolute;
  width: 20px;
  height: 2px;
  background: #2a5298;
  bottom: -5px;
  left: 10px;
  animation: flip 2s infinite;
}

.nav-sphere {
  position: relative;
  width: 50px;
  height: 50px;
  transition: all 0.3s ease;
}

.nav-sphere.is-expanded {
  width: 300px;
  height: auto;
}

.sphere-toggle {
  width: 40px;
  height: 40px;
  background: #2a5298;
  border: none;
  border-radius: 50%;
  cursor: pointer;
  font-size: 18px;
  color: white;
  transition: transform 0.3s;
}

.sphere-toggle:hover {
  transform: rotate(90deg);
}

.nav-items {
  display: none;
  flex-direction: column;
  gap: 15px;
  padding: 50px 20px 20px;
  position: absolute;
  top: 100%;
  right: 0;
  background: #ffffff;
  box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
  border-radius: 0 0 10px 10px;
}

.nav-sphere.is-expanded .nav-items {
  display: flex;
}

.nav-planet,
.user-planet {
  display: flex;
  align-items: center;
  gap: 10px;
  color: #2a5298;
  text-decoration: none;
  padding: 10px;
  background: #f0f0f0;
  border-radius: 25px;
  cursor: pointer;
  transition: transform 0.3s;
}

.nav-planet:hover,
.user-planet:hover {
  transform: translateX(10px);
  background: #e0e0e0;
}

.planet-icon {
  font-size: 20px;
  width: 30px;
  text-align: center;
}

.planet-label {
  font-weight: 500;
}

.user-satellite {
  position: absolute;
  right: 0;
  top: 100%;
  margin-top: 10px;
  background: #ffffff;
  border-radius: 10px;
  padding: 10px;
  min-width: 200px;
  color: #2a5298;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
}

.satellite-item {
  display: block;
  padding: 8px 15px;
  text-decoration: none;
  color: #2a5298;
  border-radius: 5px;
  transition: background 0.3s;
}

.satellite-item:hover {
  background: #f0f0f0;
}

.logout-btn {
  background: none;
  border: none;
  width: 100%;
  text-align: left;
}

.orbit-enter-active,
.orbit-leave-active {
  transition: all 0.3s ease;
}
.orbit-enter-from,
.orbit-leave-to {
  opacity: 0;
  transform: scale(0.8);
}

@keyframes flip {
  0% {
    transform: rotate(0deg);
  }
  50% {
    transform: rotate(10deg);
  }
  100% {
    transform: rotate(0deg);
  }
}

@media (max-width: 768px) {
  .content-wrapper {
    padding: 0 10px;
  }

  .nav-sphere.is-expanded {
    width: 250px;
  }
}
</style>
