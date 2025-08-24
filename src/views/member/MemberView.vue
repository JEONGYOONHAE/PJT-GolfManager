<template>
  <MemberList></MemberList>
</template>

<script>
// @ is an alias to /src

import MemberList from '@/components/MemberList.vue'

export default ({
  components: {
    MemberList
  }
})
</script>

<style scoped>
  @import '@/assets/css/member.css'
</style>
