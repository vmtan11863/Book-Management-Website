<!-- Header.vue -->
<template>
  <header id="header-admin">
    <div class="header-container">
      <!-- Logo -->
      <div class="logo-section">
        <router-link to="/admin" class="logo-link">
          <i class="fa-solid fa-book-open logo-icon"></i>
          <span class="logo-text">Admin Thư Viện</span>
        </router-link>
      </div>

      <!-- Navigation -->
      <nav class="main-nav">
        <ul class="nav-list">
          <li class="nav-item" :class="{ active: $route.path === '/admin' }">
            <router-link to="/admin" class="nav-link">
              <i class="fa-solid fa-home"></i> Trang chủ
            </router-link>
          </li>
          <li
            class="nav-item"
            v-if="isLoggedIn"
            :class="{ active: $route.path === '/admin/book' }"
          >
            <router-link to="/admin/book" class="nav-link">
              <i class="fa-solid fa-book"></i> Quản lý sách
            </router-link>
          </li>
          <li
            class="nav-item"
            v-if="isLoggedIn"
            :class="{ active: $route.path === '/admin/borrowBook' }"
          >
            <router-link to="/admin/borrowBook" class="nav-link">
              <i class="fa-solid fa-check"></i> Mượn trả
            </router-link>
          </li>
          <li
            class="nav-item"
            v-if="isLoggedIn"
            :class="{ active: $route.path === '/admin/staff' }"
          >
            <router-link to="/admin/staff" class="nav-link">
              <i class="fa-solid fa-user"></i> Nhân viên
            </router-link>
          </li>
          <li
            class="nav-item"
            v-if="isLoggedIn"
            :class="{ active: $route.path === '/admin/reader' }"
          >
            <router-link to="/admin/reader" class="nav-link">
              <i class="fa-solid fa-users"></i> Độc giả
            </router-link>
          </li>
          <li
            class="nav-item"
            v-if="isLoggedIn"
            :class="{ active: $route.path === '/admin/publisher' }"
          >
            <router-link to="/admin/publisher" class="nav-link">
              <i class="fa-solid fa-shop"></i> Nhà xuất bản
            </router-link>
          </li>
        </ul>
      </nav>

      <!-- User Actions -->
      <div class="user-actions">
        <div class="user-menu" @click="toggleUserMenu">
          <i class="fa-solid fa-user user-icon"></i>
          <span class="user-label">{{ isLoggedIn ? "Admin" : "Khách" }}</span>
        </div>
        <transition name="fade">
          <div class="user-dropdown" v-if="isUserMenuOpen">
            <template v-if="isLoggedIn">
              <button @click="logout" class="dropdown-item">
                <i class="fa-solid fa-sign-out"></i> Đăng xuất
              </button>
            </template>
            <template v-else>
              <router-link to="/admin/login" class="dropdown-item">
                <i class="fa-solid fa-right-to-bracket"></i> Đăng nhập
              </router-link>
            </template>
          </div>
        </transition>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: "AdminHeader",
  data() {
    return {
      isLoggedIn: false,
      isUserMenuOpen: false,
    };
  },
  methods: {
    logout() {
      localStorage.removeItem("Admin_token");
      this.isLoggedIn = false;
      alert("Bạn đã đăng xuất thành công");
      this.$router.push("/admin/login");
    },
    checkLoginStatus() {
      const token = localStorage.getItem("Admin_token");
      this.isLoggedIn = !!token;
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
      this.isUserMenuOpen = false;
    },
  },
};
</script>

<style scoped>
.header-container {
  background: #ffffff;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 15px 30px;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 1000;
}

.logo-section {
  flex-shrink: 0;
}

.logo-link {
  display: flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
}

.logo-icon {
  font-size: 28px;
  color: #2a5298;
}

.logo-text {
  font-size: 24px;
  font-weight: bold;
  color: #2a5298;
  font-family: "Arial", sans-serif;
}

.main-nav {
  flex-grow: 1;
}

.nav-list {
  display: flex;
  list-style: none;
  margin: 0;
  padding: 0;
  gap: 20px;
}

.nav-item {
  position: relative;
}

.nav-link {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #333;
  text-decoration: none;
  font-weight: 500;
  font-size: 16px;
  padding: 8px 12px;
  transition: color 0.3s, background 0.3s;
}

.nav-link:hover {
  color: #2a5298;
  background: #f0f0f0;
  border-radius: 5px;
}

.nav-link i {
  font-size: 18px;
}

.nav-item.active .nav-link {
  color: #2a5298;
  font-weight: bold;
}

.user-actions {
  position: relative;
}

.user-menu {
  display: flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  padding: 8px 12px;
  border-radius: 5px;
  transition: background 0.3s;
}

.user-menu:hover {
  background: #f0f0f0;
}

.user-icon {
  font-size: 20px;
  color: #2a5298;
}

.user-label {
  font-size: 16px;
  color: #333;
  font-weight: 500;
}

.user-dropdown {
  position: absolute;
  top: 100%;
  right: 0;
  background: #ffffff;
  border-radius: 5px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  min-width: 150px;
  padding: 10px 0;
  z-index: 1000;
}

.dropdown-item {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 20px;
  color: #333;
  text-decoration: none;
  background: none;
  border: none;
  width: 100%;
  text-align: left;
  font-size: 16px;
  transition: background 0.3s;
}

.dropdown-item:hover {
  background: #f0f0f0;
}

.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

@media (max-width: 768px) {
  .header-container {
    padding: 10px 15px;
  }

  .nav-list {
    flex-wrap: wrap;
    gap: 10px;
  }

  .nav-link {
    font-size: 14px;
    padding: 6px 8px;
  }

  .logo-text {
    font-size: 20px;
  }

  .logo-icon {
    font-size: 24px;
  }
}
</style>
