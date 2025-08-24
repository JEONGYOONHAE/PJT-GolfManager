<template>
  <div class="html-container">
    <form @submit.prevent="submitForm">
      <div class="input-container">
        <h1 id="title">엔돌핀 골프 매니저</h1>
        <p class="subtitle">비밀번호를 입력하세요.</p>
        <input type="text" class="pwInput" v-model="password">
        <div>
          <button type="submit" class="loginBtn">로그인</button>
        </div>
      </div>
    </form>
  </div>
</template>
<script>
import { loginUser } from '@/api/index'

export default ({
  data () {
    return {
      password: ''
    }
  },
  methods: {
    async submitForm () {
      console.log('test')
      const userData = {
        password: this.password
      }
      const response = await loginUser(userData)
      console.log(response)
      this.$router.push('/member')
    }
  }
})
</script>
<style scoped>
  @import '@/assets/css/login.css'
</style>
