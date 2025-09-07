<template>
  <form @submit.prevent="login" class="login-form">
    <div class="form-group">
      <input
        type="text"
        class="form-control"
        id="username"
        v-model="username"
        maxlength="20"
        placeholder="Tên tài khoản"
        required
      />
    </div>
    <div class="form-group">
      <input
        type="password"
        class="form-control"
        id="password"
        v-model="password"
        minlength="6"
        placeholder="Mật khẩu"
        required
      />
    </div>
    <div class="login-button">
      <button type="submit" class="btn btn-primary">Đăng nhập</button>
    </div>
  </form>
</template>

<script>
export default {
  data() {
    return {
      username: "",
      password: "",
    };
  },
  methods: {
    login() {
      this.$emit("login", {
        USERNAME: this.username,
        PASSWORD: this.password,
      });
    },
  },
};
</script>

<style scoped>
/* Reset and Base Styles */
* {
  box-sizing: border-box;
}

a {
  text-decoration: none;
}

/* Login Form */
.login-form {
  background: #ffffff;
  max-width: 450px;
  margin: 50px auto;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
  border: 1px solid #e0e0e0;
  transition: transform 0.3s ease;
}

.login-form:hover {
  transform: translateY(-3px);
}

.login-title {
  text-align: center;
  margin-bottom: 30px;
  color: #2a5298;
  font-family: "Arial", sans-serif;
  font-size: 28px;
  font-weight: 700;
}

.form-group {
  display: flex;
  flex-direction: column;
  margin-bottom: 20px;
}

.form-group label {
  width: auto;
  margin-bottom: 8px;
  font-size: 16px;
  color: #333;
  font-weight: 500;
}

.form-control {
  width: 100%;
  padding: 12px 15px;
  border: 1px solid #ddd;
  border-radius: 8px;
  font-size: 16px;
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
}

.form-control:focus {
  outline: none;
  border-color: #2a5298;
  box-shadow: 0 0 0 3px rgba(42, 82, 152, 0.1);
}

.login-button {
  text-align: center;
  margin-top: 30px;
}

.btn-primary {
  background: #2a5298;
  color: #ffffff;
  border: none;
  padding: 12px 30px;
  border-radius: 8px;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.3s ease, transform 0.1s ease;
}

.btn-primary:hover {
  background: #1e3c72;
  transform: translateY(-2px);
}

.btn-primary:active {
  transform: translateY(0);
}

/* Responsive Design */
@media (max-width: 480px) {
  .login-form {
    max-width: 100%;
    margin: 30px 15px;
    padding: 30px 20px;
  }

  .login-title {
    font-size: 24px;
  }

  .form-control {
    font-size: 14px;
    padding: 10px 12px;
  }

  .btn-primary {
    font-size: 14px;
    padding: 10px 25px;
  }
}

/* Additional Styles from Your CSS (Updated) */
.non-admin-background {
  background-color: #f5f7fa;
}

.card {
  background-color: #ffffff;
}

.error-feedback {
  color: #e63946;
  text-align: center;
  margin-top: 10px;
}

/* Drawer (Updated) */
.offcanvas-body .nav-item {
  margin-bottom: 15px;
}

.nav-item:hover {
  color: #2a5298;
}

.active {
  color: #2a5298;
  font-weight: bold;
}

/* Form (Updated) */
.input-form {
  width: 100%;
  margin-bottom: 15px;
}

.admin-button {
  display: flex;
  justify-content: center;
  gap: 15px;
}

.admin-button button:hover {
  background-color: #333;
}

.input-form .gender {
  display: flex;
  gap: 15px;
  margin-top: 10px;
  margin-bottom: 10px;
}

/* List book, publisher, reader, staff, borrowBook */
.borrowBook-list {
  display: flex;
  justify-content: space-between;
  padding: 0 15px;
}

/* Button Click */
.button-click {
  display: flex;
  justify-content: center;
  gap: 50px;
}

img {
  width: 100%;
  height: auto;
}

.input-group {
  width: 100%;
}

.add-title,
.edit-title {
  text-align: center;
  color: #2a5298;
  font-size: 24px;
  margin-bottom: 20px;
}

.add-button {
  text-align: center;
  margin-top: 30px;
}

.add-button button {
  margin: 15px;
  margin-top: 0;
}

.total {
  text-align: center;
  padding: 20px 0;
  color: #333;
  background: #f0f0f0;
  border-radius: 8px;
  margin: 20px 0;
}

.total h4 {
  padding-bottom: 10px;
  font-size: 20px;
}

.flex-total i {
  margin: 0 8px;
}

.navbar-nav li i {
  padding-right: 8px;
}

/* User Header (Updated) */
#header-user .icon {
  width: 40%;
}

#header-user .icon-div {
  text-align: center;
}

#header-user {
  background-color: #ffffff;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

#header-user .header-menu {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

#header-user .nav-item {
  padding-right: 30px;
}

#header-user .nav-link:hover {
  color: #2a5298;
  font-weight: 600;
}

/* Modal (Updated) */
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.6);
  display: none;
  justify-content: center;
  align-items: center;
}

.modal.show {
  display: flex;
}

.modal-dialog {
  background-color: #ffffff;
  border-radius: 8px;
  padding: 25px;
  width: 90%;
  max-width: 500px;
}

.modal-title {
  font-size: 22px;
  margin-bottom: 15px;
  color: #2a5298;
}

.modal-body {
  margin-bottom: 25px;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
}

/* Register and Login Forms (Updated) */
#register-form-user,
#login-form-user {
  margin: 40px auto;
}

#register-form-user {
  width: 100%;
  max-width: 600px;
}

#login-form-user {
  width: 100%;
  max-width: 500px;
}

#register-form-user .form-group,
#login-form-user .form-group {
  width: 100%;
  max-width: 400px;
  margin: 0 auto;
  margin-bottom: 25px;
}

#register-form-user #register-button,
#login-form-user #login-button {
  text-align: center;
  margin: 30px 0;
}

#register-title-user,
#login-title-user {
  text-align: center;
  margin: 40px 0;
  font-size: 28px;
  color: #2a5298;
  font-weight: 700;
}

#login-link,
#register-link {
  text-align: center;
  margin-top: 20px;
}

.error-text {
  text-align: center;
  color: #e63946;
}

#register-form-user #register-button button:hover,
#login-form-user #login-button button:hover {
  background-color: #2a5298;
  color: #ffffff;
}

/* Sách (Updated) */
.borrow-button {
  text-align: center;
  margin-top: 20px;
}

.search-input {
  width: 100%;
  max-width: 500px;
  margin: 20px auto;
}

/* Form thay đổi thông tin độc giả (Updated) */
#gender-radio {
  display: flex;
  justify-content: flex-start;
  gap: 20px;
}

#gender-radio label {
  width: auto;
  margin-right: 15px;
}

/* Trang thông tin độc giả (ReaderInformation) (Updated) */
#reader-info {
  padding-left: 40px;
}

#reader-link a:hover {
  color: #2a5298;
  text-decoration: underline;
}

#reader-link {
  height: 100%;
}

/* Footer (Updated) */
footer {
  background-color: #2a5298;
  padding: 40px 0;
}

footer .info a {
  text-decoration: none;
  color: #ffffff;
}

footer .info a:hover {
  text-decoration: underline;
}

footer .fa-twitter {
  color: #1da1f2;
}

footer #footer-end {
  text-align: center;
  padding-top: 20px;
  border-top: 1px solid rgba(255, 255, 255, 0.2);
}

footer p {
  color: #ffffff;
  margin: 5px 0;
}
</style>
