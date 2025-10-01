<template>
  <div>
    <h1>상품 상세정보</h1>
    <p>상품 이름: {{ name }}</p>
    <p>상품 가격: {{ price }}</p>
    <button @click="goBack">⬅️ 목록으로 돌아가기</button>
  </div>
</template>
<script setup>
import { ref } from "vue";
import { useRoute, useRouter } from "vue-router";
// userRoute() - 현재 페이지 정보 가져오는 기능
// 지금 페이지의 주소와 정보를 가져오는 것.
const route = useRoute();
// userRouter() - 다른 페이지로 이동시키는 기능
const router = useRouter();
// url 에서 params 가져오기
const name = ref(route.params.name);
const price = ref(route.params.price);
// 뒤로돌아가기 버튼 기능
const goBack = () => {
    router.back() //바로 전 페이지로 이동(브라우저의 뒤로가기와 같은 기능)
};
</script>
<style scoped></style>
