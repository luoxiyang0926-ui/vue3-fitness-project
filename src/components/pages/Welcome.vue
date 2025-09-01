<!-- 欢迎页面 -->
<template>
  <section id="welcome">
    <div class="benefits">
      <h2>Complete this program<br />if you want...</h2>
      <div>
        <p>✅ Follow a simple program with proven results.</p>
        <p>✅ Get fit, healthy, strong and absolutely shredded.</p>
        <p>✅ Learn more about gym, training and technique</p>
      </div>
    </div>
    <div>
      <h3>The Training Plan</h3>
      <p>
        This training plan follows a structure known as the
        <strong>Bro Split</strong>.
      </p>
      <h5><i>Push &rarr; Pull &rarr; Legs &rarr; Repeat</i></h5>
    </div>
    <!-- card的样式是fanta.css中带有的 -->
    <div class="card challenge">
      <h3>🔥 Your Challenge</h3>
      <p>Complete all the workouts and track your progress along the way!</p>
      <p>Do you accept?</p>
      <button @click="() => handleChangeDispay(2)">Begin &rarr;</button>
    </div>
  </section>
  <!-- 媒体查询@media：用于根据不同的设备特性（如屏幕尺寸、分辨率、设备类型等）应用不同的样式规则。 -->
</template>

<script setup>
let {handleChangeDispay} = defineProps({
  handleChangeDispay:Function
})
</script>

<style scoped>
#welcome,
.challenge,
.benefits {
  display: flex;
  flex-direction: column;
}

#welcome {
  gap: 1.5rem;
}

.benefits {
  gap: 0.5rem;
}

.challenge {
  gap: 0.25rem;
}

@media (min-width: 640px) {
  #welcome {
    gap: 2rem;
    padding: 1rem 0;
  }

  .benefits {
    gap: 1rem;
  }
}
</style>
