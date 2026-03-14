<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue';

const display = ref('0');
const firstValue = ref(null);
const operator = ref(null);
const waitingForSecondValue = ref(false);
const pressedKeys = ref(new Set());

function pressKeyVisual(keyId) {
  if (!keyId) return;
  pressedKeys.value.add(keyId);
}

function releaseKeyVisual(keyId) {
  if (!keyId) return;
  pressedKeys.value.delete(keyId);
}

function isPressed(keyId) {
  return pressedKeys.value.has(keyId);
}

function mapKeyboardToKeyId(key) {
  if (/^[0-9]$/.test(key)) return `digit-${key}`;
  if (key === '.') return 'dot';
  if (key === '+') return 'plus';
  if (key === '-') return 'minus';
  if (key === '*' || key === 'x' || key === 'X') return 'multiply';
  if (key === '/') return 'divide';
  if (key === '%') return 'percent';
  if (key === 'Enter' || key === '=') return 'equals';
  if (key === 'Escape' || key.toLowerCase() === 'c') return 'ac';
  return null;
}

function inputDigit(digit) {
  if (waitingForSecondValue.value) {
    display.value = digit;
    waitingForSecondValue.value = false;
    return;
  }

  display.value = display.value === '0' ? digit : display.value + digit;
}

function inputDot() {
  if (waitingForSecondValue.value) {
    display.value = '0.';
    waitingForSecondValue.value = false;
    return;
  }

  if (!display.value.includes('.')) {
    display.value += '.';
  }
}

function clearDisplay() {
  display.value = '0';
  firstValue.value = null;
  operator.value = null;
  waitingForSecondValue.value = false;
}

function toggleSign() {
  const value = parseFloat(display.value);
  if (value === 0) return;
  display.value = String(value * -1);
}

function inputPercent() {
  const value = parseFloat(display.value);
  display.value = String(value / 100);
}

function performCalculation(a, b, op) {
  if (op === '+') return a + b;
  if (op === '-') return a - b;
  if (op === 'x') return a * b;
  if (op === '÷') return b === 0 ? 'Error' : a / b;
  return b;
}

function handleOperator(nextOperator) {
  const inputValue = parseFloat(display.value);

  if (firstValue.value === null) {
    firstValue.value = inputValue;
  } else if (operator.value && !waitingForSecondValue.value) {
    const result = performCalculation(firstValue.value, inputValue, operator.value);
    display.value = result === 'Error' ? result : String(Number(result.toFixed(10)));
    firstValue.value = result === 'Error' ? null : parseFloat(display.value);
  }

  waitingForSecondValue.value = true;
  operator.value = nextOperator;
}

function calculateResult() {
  if (!operator.value || waitingForSecondValue.value) return;

  const inputValue = parseFloat(display.value);
  const result = performCalculation(firstValue.value, inputValue, operator.value);

  display.value = result === 'Error' ? result : String(Number(result.toFixed(10)));
  firstValue.value = result === 'Error' ? null : parseFloat(display.value);
  operator.value = null;
  waitingForSecondValue.value = false;
}

function deleteLast() {
  if (waitingForSecondValue.value) return;
  if (display.value === 'Error') {
    clearDisplay();
    return;
  }

  if (display.value.length <= 1) {
    display.value = '0';
    return;
  }

  display.value = display.value.slice(0, -1);
}

function handleKeydown(event) {
  const { key } = event;
  pressKeyVisual(mapKeyboardToKeyId(key));

  if (/^[0-9]$/.test(key)) {
    inputDigit(key);
    return;
  }

  if (key === '.') {
    inputDot();
    return;
  }

  if (key === '+' || key === '-') {
    handleOperator(key);
    return;
  }

  if (key === '*' || key === 'x' || key === 'X') {
    handleOperator('x');
    return;
  }

  if (key === '/') {
    handleOperator('÷');
    return;
  }

  if (key === '%') {
    inputPercent();
    return;
  }

  if (key === 'Enter' || key === '=') {
    event.preventDefault();
    calculateResult();
    return;
  }

  if (key === 'Backspace') {
    deleteLast();
    return;
  }

  if (key === 'Escape' || key.toLowerCase() === 'c') {
    clearDisplay();
  }
}

function handleKeyup(event) {
  releaseKeyVisual(mapKeyboardToKeyId(event.key));
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown);
  window.addEventListener('keyup', handleKeyup);
});

onBeforeUnmount(() => {
  window.removeEventListener('keydown', handleKeydown);
  window.removeEventListener('keyup', handleKeyup);
});
</script>

<template>
  <main class="page">
    <section class="calculator" role="application" aria-label="Calculator">
      <div class="display">{{ display }}</div>

      <div class="keys">
        <button :class="['key', 'key-function', { 'key-pressed': isPressed('ac') }]" @click="clearDisplay">AC</button>
        <button class="key key-function" @click="toggleSign">+/-</button>
        <button :class="['key', 'key-function', { 'key-pressed': isPressed('percent') }]" @click="inputPercent">%</button>
        <button :class="['key', 'key-operator', { 'key-pressed': isPressed('divide') }]" @click="handleOperator('÷')">÷</button>

        <button :class="['key', { 'key-pressed': isPressed('digit-7') }]" @click="inputDigit('7')">7</button>
        <button :class="['key', { 'key-pressed': isPressed('digit-8') }]" @click="inputDigit('8')">8</button>
        <button :class="['key', { 'key-pressed': isPressed('digit-9') }]" @click="inputDigit('9')">9</button>
        <button :class="['key', 'key-operator', { 'key-pressed': isPressed('multiply') }]" @click="handleOperator('x')">x</button>

        <button :class="['key', { 'key-pressed': isPressed('digit-4') }]" @click="inputDigit('4')">4</button>
        <button :class="['key', { 'key-pressed': isPressed('digit-5') }]" @click="inputDigit('5')">5</button>
        <button :class="['key', { 'key-pressed': isPressed('digit-6') }]" @click="inputDigit('6')">6</button>
        <button :class="['key', 'key-operator', { 'key-pressed': isPressed('minus') }]" @click="handleOperator('-')">-</button>

        <button :class="['key', { 'key-pressed': isPressed('digit-1') }]" @click="inputDigit('1')">1</button>
        <button :class="['key', { 'key-pressed': isPressed('digit-2') }]" @click="inputDigit('2')">2</button>
        <button :class="['key', { 'key-pressed': isPressed('digit-3') }]" @click="inputDigit('3')">3</button>
        <button :class="['key', 'key-operator', { 'key-pressed': isPressed('plus') }]" @click="handleOperator('+')">+</button>

        <button :class="['key', 'key-zero', { 'key-pressed': isPressed('digit-0') }]" @click="inputDigit('0')">0</button>
        <button :class="['key', { 'key-pressed': isPressed('dot') }]" @click="inputDot">.</button>
        <button :class="['key', 'key-operator', { 'key-pressed': isPressed('equals') }]" @click="calculateResult">=</button>
      </div>
    </section>
  </main>
</template>
