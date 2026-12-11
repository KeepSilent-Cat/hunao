<script setup>
import hunaoLogo from '../assets/hunao_logo.png'
</script>

<template>
  <div class="start">
    <div class="hunaologo-stage">
      <img :src="hunaoLogo" alt="狐闹法庭" class="hunao-logo"/>
    </div>
    <p class="start-title">你这不是狐闹嘛？</p>
    <p class="start-hint">开庭准备中</p>
  </div>
  
</template>

<style>
.start {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  gap: 20px;
  background: var(--snow-bg);
}

.hunaologo-stage {
  width: 240px;
  height: 240px;
  border-radius: 50%;
  background: radial-gradient(circle,var(--snow-card) 0%,var(--snow-bg) 70%);
  display: flex;
  justify-content: center;
  align-items: center;
  animation: fade-in 0.6s ease-out backwards;
}

.hunao-logo {
  display: block;
  width: 170px;
  transform-origin: 50% 90%;
  filter: drop-shadow(0 12px 20px var(--shadow-fox));
  animation: sway 3s ease-in-out infinite;
}

.start-title {
  font-size: 22px;
  font-weight: 600;
  color: var(--ink-main);
}

.start-hint {
  font-size: 14px;
  color: var(--ink-light);
}

/* 入场动画 */
.start-title,
.start-hint {
  animation: fade-in 0.6s ease-out backwards;
}

@keyframes fade-in {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}

@keyframes sway {
  0%, 100% { transform: rotate(-2deg) translateY(0); }
  50%      { transform: rotate(2deg)  translateY(-4px); }
}

/* 省略循环 */
.start-hint::after {
  content: '...';
  animation: dots 1.5s steps(4, end) infinite;
}
 
@keyframes dots {
  0%   { content: ''; }
  25%  { content: '.'; }
  50%  { content: '..'; }
  75%  { content: '...'; }
}
</style>
