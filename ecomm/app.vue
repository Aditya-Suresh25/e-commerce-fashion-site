<template>
  <NuxtPage />
</template>

<script setup>
const user = useCurrentUser()
const router = useRouter()
onMounted(
  () => {
    watch(user,(currentUser,prevUser) => {
      if(prevUser && !currentUser){
        return router.replace('/login')
      }
    })
  }
)
useHead({
  script: [
    {
      src: "https://checkout.razorpay.com/v1/checkout.js",
      defer: true
    }
  ]
})
</script>

