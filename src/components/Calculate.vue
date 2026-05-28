<template>
<div id="app">
  <div class="container">
    <div class="answer">{{ answer }}</div>
    <div class="display">{{ expression || display}}</div>
    <div  class="btn operator" id="clear" @click="clear">C</div>
    <div class="btn operator" id="sign" @click="sign">+/-</div>
    <div class="btn operator" id="precent" @click="precent">%</div>
    <div class="btn operator" id="divide" @click="inputOperator('/')">/</div>

    <div class="btn" id="seven" @click="inputDigit(7)">7</div>
    <div class="btn" id="eight" @click="inputDigit(8)">8</div>
    <div class="btn" id="nine" @click="inputDigit(9)">9</div>

    <div class="btn operator" id="multiply" @click="inputOperator('*')">*</div>

    <div class="btn" id="four" @click="inputDigit(4)">4</div>
    <div class="btn" id="five" @click="inputDigit(5)">5</div>
    <div class="btn" id="six" @click="inputDigit(6)">6</div>

    <div class="btn operator" id="minus" @click="inputOperator('-')">-</div>

    <div class="btn" id="one" @click="inputDigit('1')">1</div>
    <div class="btn" id="two" @click="inputDigit('2')">2</div>
    <div class="btn" id="three" @click="inputDigit('3')">3</div>

    <div class="btn operator" id="plus" @click="inputOperator('+')">+</div>
    <div class="btn" id="zero" @click="inputDigit('0')">0</div>
    <div class="btn" @click="dot">.</div>

    <div class="btn equal" id="equal" @click="equal">=</div>
  </div>
</div>
</template>

<script>
export default {
  name: "Calculate",

  data() {
    return {
      display: '0', // ui update
      answer: '', // show result
      prevValue: null, // first value
      operator: null, // change the result
      waitNext: false, // new number after operator
      expression: ''
    }
  },

  methods: {
    inputDigit(digit) {
      if(this.waitNext) {
        this.display = String(digit)
        this.expression = this.expression + String(digit) // 10 + 10 show full text
        this.waitNext = false
        return
      }
      if(this.display === '0') {
        this.display = String(digit)
        this.expression = String(digit)
      } else {
        this.display = this.display + String(digit)
        this.expression = this.expression + String(digit)
      }
    },
    // dot - добавляем дробную часть
    dot() {
      if(this.waitNext) {
        this.display = '0.'
        this.waitNext = false;
        return
      }
      if(!this.display.includes('.')) {
        this.display += '.'
      }
    },

    inputOperator(oper) {
      this.prevValue = parseFloat(this.display)
      this.operator = oper;
      this.waitNext = true;
      this.expression = this.display + ' ' + oper + ' ';
    },
    // суммировать числа
    equal() {
      if(this.operator === null) return
      if(this.waitNext) return

      const firstNumber = this.prevValue
      const secondNumber = parseFloat(this.display)

      let result
      switch(this.operator) {
        case '+':
          result = firstNumber + secondNumber
              break
        case '-':
          result = firstNumber - secondNumber
              break
        case '*':
          result = firstNumber * secondNumber
              break
        case '/':
          result = firstNumber / secondNumber
              break
      }

      this.answer = `${firstNumber} ${this.operator} ${secondNumber} =`
      if(typeof result === 'number') {
        this.display = String(parseFloat(result.toFixed(10)))
      } else {
        this.display = result;
      }
      // сброс оператора - к новому результату
      this.operator = null
      this.prevValue = null
      this.waitNext = true
      this.expression = ''
    },

    clear() {
      this.display = '0';
      this.answer = '';
      this.prevValue = null;
      this.operator = null;
      this.waitNext = false;
      this.expression = '';
    },

    sign() {
      // number * -1
      this.display = String(parseFloat(this.display) * -1);
    },
    precent() {
      this.display = String(parseFloat(this.display) / 100);
    },
  }
}
</script>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

#app {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: #1c1c1e;
}

.container {
  display: grid;
  grid-template-columns: repeat(4, 70px);
  grid-template-rows: 50px 80px repeat(5, 70px);
  gap: 12px;
  background: #1c1c1e;
  padding: 20px;
  border-radius: 20px;
}

.answer {
  grid-column: span 4;
  text-align: right;
  color: #888;
  font-size: 16px;
  font-family: monospace;
  padding: 0 6px;
  align-self: end;
}

.display {
  grid-column: span 4;
  text-align: right;
  color: #fff;
  font-size: 48px;
  font-weight: 300;
  font-family: monospace;
  padding: 0 6px;
  align-self: end;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.btn {
  display: flex;
  justify-content: center;
  align-items: center;
  background: #333333;
  color: #fff;
  font-size: 22px;
  font-weight: 400;
  border-radius: 50%;
  cursor: pointer;
  user-select: none;
  transition: filter 0.1s;
}

.btn:active {
  filter: brightness(1.4);
}

.operator {
  background: #ff9f0a;
  color: #fff;
}

.equal {
  background: #ff9f0a;
  color: #fff;
}

.zero {
  grid-column: span 2;
  border-radius: 35px;
  justify-content: flex-start;
  padding-left: 26px;
}
</style>