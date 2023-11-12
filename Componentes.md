# Input Component 👩‍💻

O componente `Input` é utilizado para criar uma entrada de texto personalizada com suporte a ícone e opção de ocultar ou exibir a senha.

## Como Usar 🚀

Para utilizar o componente `Input`, basta importá-lo e adicioná-lo ao seu código. Aqui está um exemplo de uso básico:

```jsx
import { Input } from 'caminho/para/Input';
import { Lock} from 'lucide-react-native';
import React from 'react';

const MeuComponente = () => {
  return (
    <Input
      icon={Lock}
      secureTextEntry={true}
      placeholder="Digite sua senha"
      autoCapitalizeOn="none"
      autoCorrectOn={false}
      keyboardType="default"
    />
  );
};

export default MeuComponente;
```
## Props 🛠️

### `icon: Icon` 🚀

Ícone que será exibido à esquerda do campo de entrada. Deve ser um componente Lucide React Native.

### `secureTextEntry?: boolean` 🔐

Se verdadeiro, oculta o texto digitado, útil para senhas. (Opcional)

### `placeholder: string` 📝

Texto de espaço reservado que aparecerá no campo de entrada.

### `autoCapitalizeOn?: string | any` 🌐

Controla a capitalização automática do texto de entrada. (Opcional)

### `autoCorrectOn: boolean` ✅

Se verdadeiro, habilita a correção automática do texto de entrada.

### `keyboardType: string | any` ⌨️

Define o tipo de teclado a ser exibido. Pode ser "default", "numeric", "email-address", etc.

## Exemplo de Uso 🚀

```jsx
import { Input } from 'caminho/para/Input';
import { Eye, EyeOff } from 'lucide-react-native';
import React from 'react';

const ExampleComponent = () => {
  return (
    <Input
      icon={Eye} // Substitua por um ícone Lucide React Native desejado
      secureTextEntry={true}
      placeholder="Digite sua senha"
      autoCapitalizeOn="none"
      autoCorrectOn={false}
      keyboardType="default"
    />
  );
};

export default ExampleComponent;
