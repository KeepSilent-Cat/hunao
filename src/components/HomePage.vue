<script setup>
import { ref } from 'vue'

const hunao_mode = ref('实名')                 // '实名举闹' | '匿名举闹'
const hunao_you = ref('')                     // 原闹 （实名举闹才填）
const hunao_who = ref('')                     // 被闹
const hunao_thing = ref('')                   // 狐闹事项
const hunao_image = ref([])                     // 狐闹证物图片（base64数组）

const mecallyou_hunao = '狐闹，我来告诉你有多狐闹'
const hunao_levels = ['建议多学学怎么狐闹','小打小闹', '应该去大闹天宫', '简直是狐闹！', mecallyou_hunao]
const hunao_level = ref('小打小闹')              // 狐闹等级，默认小打小闹
const hunao_level_custom = ref('')               // 自定义等级的文本

// 选图
function pickImage(e) {
  const files = Array.from(e.target.files)
  files.forEach(f => {
    const reader = new FileReader()
    reader.onload = () => hunao_image.value.push(reader.result)
    reader.readAsDataURL(f)
  })
  e.target.value = ''   // 清空，否则连续选同一张不会触发change
}

function removeEvidence(i) {
  hunao_image.value.splice(i, 1)
}

function submit() {
  // 匿名时不需要名字，直接叫"匿名举闹"
  const name = hunao_mode.value === '匿名' ? '匿名举闹' : hunao_you.value
  if (hunao_mode.value === '实名' && !name) {
    alert('狐闹，没有原闹可开不了庭！')
    return
  }
  if (!hunao_who.value) {
    alert('狐闹，没有被闹可开不了庭！')
    return
  }
  // 文本和证物至少有一样
  if (!hunao_thing.value && hunao_image.value.length === 0) {
    alert('狐闹，案情和证物总得来一样吧？')
    return
  }
  // 选自定义狐闹等级空着
  if (hunao_level.value === mecallyou_hunao && !hunao_level_custom.value) {
    alert('那到底有多狐闹？你倒是说啊！')
    return
  }

  const level = hunao_level.value === mecallyou_hunao ? hunao_level_custom.value : hunao_level.value

  console.log('都别闹，准备开庭！', {
    hunao_you: name,
    hunao_who: hunao_who.value,
    hunao_thing: hunao_thing.value,
    hunao_image: hunao_image.value.length + '张证物',
    hunao_level: level
  })
}
</script>

<template>
  <div class="home">
    <header class="home-header">
      <img src="/hunao_logo.png" alt="狐闹" class="header-logo" />
      <span>狐闹</span>
    </header>

    <div class="case-card">
      <!-- 举闹方式：实名 / 匿名 -->
      <div class="field">
        <span class="field-label">举闹方式</span>
            <div class="hunao_level-group">
                <button class="hunao_level-btn" :class="{ active: hunao_mode === '实名' }"
                        @click="hunao_mode = '实名'">实名举闹</button>
                <button class="hunao_level-btn" :class="{ active: hunao_mode === '匿名' }"
                        @click="hunao_mode = '匿名'">匿名举闹</button>
            </div>
      </div>

      <!-- 原闹：只有实名才显示 -->
      <label v-if="hunao_mode === '实名'" class="field">
        <span class="field-label">原闹</span>
        <input v-model="hunao_you" class="field-input" placeholder="比如：观众A" />
      </label>

      <label class="field">
        <span class="field-label">被闹</span>
        <input v-model="hunao_who" class="field-input" placeholder="比如：某up" />
      </label>

      <div class="field">
        <span class="field-label">狐闹事项</span>
        <textarea v-model="hunao_thing" class="field-textarea" rows="4"
                  placeholder="案情经过（例我以为up要耍我，结果up没耍我，这不狐闹吗？）："></textarea>
        <!-- 举证区：上传按钮 + 缩略图 -->
        <div class="evidence-grid">
          <div v-for="(img, i) in hunao_image" :key="i" class="evidence-item">
            <img :src="img" />
            <button class="evidence-del" @click="removeEvidence(i)">×</button>
          </div>
          <label class="evidence-add">
            ＋ 举证
            <input type="file" accept="image/*" multiple hidden @change="pickImage" />
          </label>
        </div>
      </div>

      <div class="field">
        <span class="field-label">有多狐闹？</span>
        <div class="hunao_level-group">
          <button v-for="l in hunao_levels" :key="l" class="hunao_level-btn"
                  :class="{ active: hunao_level === l }"
                  @click="hunao_level = l">{{ l }}</button>
        </div>
        <!-- 选中"我来告诉你"时才出现的自定义输入框 -->
        <input v-if="hunao_level === mecallyou_hunao" v-model="hunao_level_custom"
               class="field-input" placeholder="好，你来说说有多狐闹" />
      </div>

      <button class="submit-btn" @click="submit">开庭庭审 →</button>
    </div>
  </div>
</template>

<style src="./HomePage.css"></style>
