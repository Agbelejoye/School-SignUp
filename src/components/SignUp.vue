<template>
  <div class="main">
    <div class="login-card text-center">
    <div class="profile-icon">
      <img src="https://imgs.search.brave.com/quF5EJvHmQiPn1Mo51HZYf3gIcbYRjbNIaRFeUUHGiQ/rs:fit:500:0:1:0/g:ce/aHR0cHM6Ly9pbWcu/ZnJlZXBpay5jb20v/cHJlbWl1bS12ZWN0/b3IvbC1jb21wYW55/LTEtbG9nby1kZXNp/Z25fNjI2OTI1LTM5/My5qcGc_c2VtdD1h/aXNfaHlicmlkJnc9/NzQwJnE9ODA" alt="Profile Icon" />
    </div>
    <form class="mt-5">
      <div class="mb-3 text-start">
        <label class="form-label"><i class="bi bi-person-fill"></i> Email ID</label>
        <input type="email" class="form-control" placeholder="Enter your email" required>
      </div>

      <div class="mb-3 text-start">
        <label class="form-label"><i class="bi bi-lock-fill"></i> Password</label>
        <input type="password" class="form-control" placeholder="Enter your password">
      </div>

      <div class="d-flex justify-content-between align-items-center mb-3">
        <div class="form-check text-start">
          <input class="form-check-input" type="checkbox" id="rememberMe">
          <label class="form-check-label" for="rememberMe">Remember me</label>
        </div>
        <a href="#" class="forgot-link">Forgot Password?</a>
      </div>

      <router-link to="/about" class="btn w-100 login-btn">LOGIN</router-link>
      <!-- <button type="submit" class="btn w-100 login-btn">LOGIN</button> -->
    </form>
  </div>
  </div>
</template>

<script setup>

</script>

<style scoped>
    .main {
      min-height: 100vh;
      background: linear-gradient(to right, #2e4c2f, #1b2e1b);
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: 'Segoe UI', sans-serif;
    }

    .login-card {
      background: rgba(255, 255, 255, 0.1);
      backdrop-filter: blur(10px);
      border-radius: 15px;
      padding: 2rem;
      box-shadow: 0 0 20px rgba(0, 0, 0, 0.3);
      width: 100%;
      max-width: 400px;
      position: relative;
      color: #fff;
    }

    .profile-icon {
      width: 80px;
      height: 80px;
      border-radius: 50%;
      overflow: hidden;
      position: absolute;
      top: -40px;
      left: 50%;
      transform: translateX(-50%);
      background: #fff;
      padding: 5px;
    }

    .profile-icon img {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      object-fit: cover;
    }

    .form-control {
      background: rgba(255, 255, 255, 0.7);
      border: none;
    }

    .form-control:focus {
      box-shadow: none;
      border: none;
    }

    .login-btn {
      background-color: #1d2e1e;
      color: white;
      border: none;
    }

    .login-btn:hover {
      background-color: #243d26;
    }

    .forgot-link {
      color: #ccc;
      font-size: 0.9rem;
    }

    @media (max-width: 576px) {
      .login-card {
        padding: 1.5rem;
      }

      .profile-icon {
        width: 70px;
        height: 70px;
        top: -35px;
      }
    }
</style>