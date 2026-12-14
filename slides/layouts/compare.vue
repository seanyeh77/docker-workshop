<script setup>
import { useSlideContext } from '@slidev/client'

defineProps({ chapter: String, near: Boolean, first: { type: String, default: '項目' }, left: String, right: String, rows: Array, reveal: Boolean })
const { $clicks } = useSlideContext()
</script>

<template>
  <div class="slidev-layout tb-compare" :class="{ near }">
    <div class="tb-chap">{{ chapter }}</div>
    <slot v-if="!near" />
    <div class="tb-center">
      <div class="tb-group">
        <div v-if="near" class="tb-title"><slot /></div>
        <div class="cmp">
          <div class="cmp-h">{{ first }}</div>
          <div class="cmp-h">{{ left }}</div>
          <div class="cmp-h">{{ right }}</div>
          <template v-for="(r, i) in rows" :key="i">
            <div class="cmp-k">{{ r[0] }}</div>
            <div class="cmp-v" :class="{ off: reveal && $clicks <= i }"><span class="cmp-t" v-html="r[1]" /></div>
            <div class="cmp-v" :class="{ off: reveal && $clicks <= i }"><span class="cmp-t" v-html="r[2]" /></div>
          </template>
        </div>
      </div>
    </div>
  </div>
</template>
