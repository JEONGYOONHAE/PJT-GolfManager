<template>
  <div>
    <div class="member">
    <div class="html-container">
      <div class="regForm">
        <h2 class="title">회원 목록</h2>
        <div class="input nameInput">
          <input type="text" class="textInput">
          <button class="regBtn">조회</button>
        </div>
        <div>
          <ul>
            <li v-for="member in members" :key="member._id">{{ member }}</li>
          </ul>
        </div>
      </div>
    </div>
  </div>
  </div>
</template>
<script>
export default {
  data () {
    return {
      members: ['정해영', '정윤해', '정지윤', '정해영', '정윤해', '정지윤', '정해영', '정윤해', '정지윤', '정해영', '정윤해', '정지윤']
    }
  },
  methods: {

  },
  components: {}
}
</script>

<style scoped>
  @import '@/assets/css/member.css'
</style>
