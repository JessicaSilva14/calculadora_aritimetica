    <template>
    <div class="container">
        <h1>Calculadora Aritmética</h1>

        <div class="calculadora">
        <!-- Entrada de números -->
        <input type="number" v-model.number="estado.num1" />

        <select v-model="estado.operacao">
            <option value="soma">+</option>
            <option value="subtracao">-</option>
            <option value="multiplicacao">*</option>
            <option value="divisao">/</option>
        </select>

        <input type="number" v-model.number="estado.num2" />

        <!-- Painel de Resultado -->
        <div class="resultado">
            <span>Resultado:</span>
            <strong>{{ resultadoCalculado }}</strong>
        </div>
        </div>
    </div>
    </template>

    <script setup>
    import { reactive, computed } from 'vue';

    const estado = reactive({
    num1: 0,
    num2: 0,
    operacao: 'soma'
    });

    const resultadoCalculado = computed(() => {
    const { num1, num2, operacao } = estado;
    switch (operacao) {
        case 'subtracao': return num1 - num2;
        case 'multiplicacao': return num1 * num2;
        case 'divisao': return num2 !== 0 ? num1 / num2 : 'Inválido';
        default: return num1 + num2;
    }
    });
    </script>

    <style lang="scss" scoped>
    /* O SEU SCSS VAI AQUI DENTRO */
    $cor-principal: #42b883;
    $cor-texto: #2c3e50;

    .container {
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    text-align: center;
    margin-top: 60px;
    color: $cor-texto;

    h1 {
        font-size: 2rem;
        margin-bottom: 30px;
    }

    .calculadora {
        display: inline-block;
        padding: 30px;
        background-color: #f9f9f9;
        border-radius: 15px;
        box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);

        input, select {
        padding: 12px;
        font-size: 1.2rem;
        border: 1px solid #ddd;
        border-radius: 8px;
        margin: 0 5px;
        outline: none;

        &:focus {
            border-color: $cor-principal;
        }
        }

        .resultado {
        margin-top: 25px;
        font-size: 1.5rem;
        padding: 15px;
        background-color: $cor-principal;
        color: white;
        border-radius: 8px;

        span {
            margin-right: 10px;
            font-weight: 300;
        }
        }
    }
    }
    </style>