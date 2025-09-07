<!-- Footer.vue -->
<template>
  <footer class="footer-modern">
    <div class="footer-wave">
      <svg viewBox="0 0 1440 120" preserveAspectRatio="none">
        <path
          fill="#2a5298"
          d="M0,64L80,69.3C160,75,320,85,480,80C640,75,800,53,960,48C1120,43,1280,53,1360,58.7L1440,64V0H1360C1280,0,1120,0,960,0C800,0,640,0,320,0C160,0,80,0,0,0Z"
        ></path>
      </svg>
    </div>

    <div class="footer-container">
      <div class="footer-content">
        <div class="footer-section logo-section">
          <div class="footer-logo">
            <span class="book-icon">📖</span>
            <span>Thư Viện</span>
          </div>
        </div>

        <div class="footer-section">
          <h3>Thông tin liên hệ</h3>
          <ul>
            <li>Web: <a href="https://lrc.ctu.edu.vn/">lrc.ctu.edu.vn</a></li>
            <li>Email: tan@ctu.edu.vn</li>
            <li>SĐT: 1900 6868</li>
          </ul>
        </div>

        <div class="footer-section">
          <h3>Tư vấn hỗ trợ</h3>
          <ul>
            <li>Gọi điện tư vấn</li>
            <li>Gọi điện khiếu nại</li>
            <li>Gọi điện trả sách</li>
          </ul>
        </div>

        <div class="footer-section">
          <h3>Kết nối</h3>
          <div class="social-links">
            <a href="https://www.facebook.com/" class="social-link">
              <i class="fa-brands fa-facebook"></i>
            </a>
            <a href="https://twitter.com/" class="social-link">
              <i class="fa-brands fa-twitter"></i>
            </a>
            <a href="https://www.youtube.com/" class="social-link">
              <i class="fa-brands fa-youtube"></i>
            </a>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        <p>© Bản quyền thuộc về Thư viện - 2025</p>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer-modern {
  background: #f8f9fa;
  position: relative;
  overflow: hidden;
  width: 100%;
}

.footer-wave {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 120px; /* Increased height for better visibility */
}

.footer-wave svg {
  width: 100%;
  height: 100%;
  display: block;
}

.footer-container {
  width: 100%;
  padding: 0 40px; /* Increased padding for better spacing */
  margin: 0;
}

.footer-content {
  max-width: 1400px; /* Increased max-width for wider content */
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  padding-top: 100px; /* Adjusted to accommodate larger wave */
  gap: 30px; /* Increased gap for better separation */
}

.footer-section {
  flex: 1;
  min-width: 200px; /* Ensures sections don't get too cramped */
}

.logo-section {
  display: flex;
  align-items: center;
}

.footer-logo {
  display: flex;
  align-items: center;
  gap: 15px; /* Increased gap */
  font-size: 28px; /* Larger logo text */
  font-weight: bold;
  color: #2a5298;
}

.footer-logo .book-icon {
  font-size: 40px; /* Larger book icon */
}

h3 {
  color: #2a5298;
  margin-bottom: 20px; /* Increased spacing */
  font-size: 20px; /* Larger heading */
}

ul {
  list-style: none;
  padding: 0;
}

ul li {
  margin-bottom: 12px; /* Increased spacing */
  color: #333;
  font-size: 16px; /* Larger text */
}

ul li a {
  color: #2a5298;
  text-decoration: none;
}

ul li a:hover {
  text-decoration: underline;
}

.social-links {
  display: flex;
  gap: 20px; /* Increased gap */
}

.social-link {
  width: 50px; /* Larger icons */
  height: 50px;
  background: #2a5298;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  text-decoration: none;
  transition: transform 0.3s;
  font-size: 24px; /* Larger icon size */
}

.social-link:hover {
  transform: scale(1.1);
}

.footer-bottom {
  max-width: 1400px; /* Match content width */
  margin: 0 auto;
  text-align: center;
  padding: 30px 0; /* Increased padding */
  color: #666;
  border-top: 1px solid #e0e0e0;
  margin-top: 30px; /* Increased spacing */
  font-size: 16px; /* Larger text */
}

@media (max-width: 768px) {
  .footer-container {
    padding: 0 20px; /* Reduced padding for mobile */
  }

  .footer-content {
    flex-direction: column;
    padding-top: 80px; /* Adjusted for mobile */
  }

  .footer-section {
    min-width: 100%; /* Full width on mobile */
  }
}
</style>
