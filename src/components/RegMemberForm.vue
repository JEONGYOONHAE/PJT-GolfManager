<template>
  <div class="member">
    <div class="html-container">
      <div class="regForm">
        <h2 class="title">ACCOUNT REGISTER</h2>
        <div class="input">
          <p>이름</p><input class="textInput" type="text" id="name">
        </div>
        <div class="input">
          <p>연락처</p><input class="textInput" type="text"  id="phone">
        </div>
        <div class="input">
          <p>등록 유형</p>
          <label>연습장</label><input class="checkInput" type="checkbox" id="type" name="regType" value="1">
          <label>레슨</label><input class="checkInput" type="checkbox" id="type" name="regType" value="2">
        </div>
        <div class="input">
          <p>등록 기간</p>
          <label>3개월 </label><input class="radioInput" type="radio" name="regValid" value="3">
          <label>6개월 </label><input class="radioInput" type="radio" name="regValid" value="6">
          <label>12개월 </label><input class="radioInput" type="radio" name="regValid" value="12">
          <div>
            <input type="date" class="dttmInput" name="regDttm" value="startDttm"> ~ <input name="regDttm" type="date" id="valid" value="endDttm">
          </div>
        </div>
        <div>
          <button class="regBtn">REGISTER</button>
        </div>
      </div>
    </div>
  </div>

</template>

<script>
// @ is an alias to /src

export default {
}
</script>

<style scoped>
  @import '@/assets/css/member.css'
</style>
