# Guia do Git Flow 🚀
O Git Flow é um modelo de fluxo de trabalho (workflow) para o controle de versão utilizando o Git. Ele fornece uma estrutura organizada para o desenvolvimento de projetos de software. Por esse motivo e outros que adotamos esse modelo de fluxo de trabalho.

## Estrutura de Branches
- **master:** A branch principal que representa a linha de produção estável do projeto. 🌟
- **develop** :A branch de desenvolvimento contínuo. Funcionalidades são mescladas aqui após testes. 🚧
- **feature/***: Branches para o desenvolvimento de novas funcionalidades. Crie a partir de develop. ✨
- **release/***: Branches para preparação de novas versões. Crie a partir de develop. 🚀
- **hotfix/***: Branches para correção de bugs críticos em produção. Crie a partir de master. 🔥

### Comandos📝
1. **Inicializar o Git Flow:**
`**git flow init 🏁**`

2. **Criar uma nova branch de recurso:**
`**git flow feature start nome-da-feature 🚀**`

3. **Concluir uma branch de recurso:**
`**git merge --no-ff feature/nome-da-feature ✅**`

4. **Iniciar uma nova branch de lançamento:**
`**git flow release start nome-da-versao 🚀**`

5. **Concluir uma branch de lançamento:**
`**git flow release finish nome-da-versao ✅**`

6. **Iniciar uma nova branch de hotfix:**
`**git flow hotfix start nome-do-hotfix 🚀**`

7. **Concluir uma branch de hotfix:**
`**git flow hotfix finish nome-do-hotfix ✅**`

A estrutura do Git Flow ajuda a manter o desenvolvimento organizado e permite a implantação de novas versões com confiança. Certifique-se de seguir as práticas recomendadas.👍

## Padrão de Commits 🚀
Este repositório adota o padrão de commits "Conventional Commits" para manter um histórico de commits organizado e informativo. O padrão de commit segue a seguinte estrutura: `<tipo>(escopo): <descrição>`

- **Tipo** (obrigatório): Representa a natureza do commit. Pode ser algo como:"feat" (💡 feature/nova funcionalidade),"fix" (🐞 correção de bug), "docs" (📚 documentação),"style" (🎨 formatação, estilo),"refactor" (🔧 refatoração de código), "test" (✅ adição de testes),"chore" (🛠️ tarefas de manutenção).

- **Escopo** (opcional): Descreve a parte específica do projeto afetada pelo commit. É útil quando o commit está relacionado a uma determinada funcionalidade, componente ou módulo.

- **Descrição** (obrigatória): É uma breve descrição do que o commit faz. Deve ser concisa e objetiva.

### Exemplos de Mensagens de Commit
Aqui estão alguns exemplos de mensagens de commit usando o padrão "Conventional Commits":

- `**feat(auth): adiciona autenticação com OAuth2**`
- `**fix(botão-login): corrige erro de formatação no botão de login**`
- `**docs(readme): atualiza informações de instalação**`
- `**refactor(api): otimiza a função de busca**`
- `**test(frontend): adiciona testes de unidade para o componente de cabeçalho**`
- `**chore(build): atualiza versão do pacote**`


#Componentes
## Input Component 👩‍💻

O componente `Input` é utilizado para criar uma entrada de texto personalizada com suporte a ícone e opção de ocultar ou exibir a senha.

### Props 🛠️

#### `icon: Icon` 🚀

Ícone que será exibido à esquerda do campo de entrada. Deve ser um componente Lucide React Native.

#### `secureTextEntry?: boolean` 🔐

Se verdadeiro, oculta o texto digitado, útil para senhas. (Opcional)

#### `placeholder: string` 📝

Texto de espaço reservado que aparecerá no campo de entrada.

#### `autoCapitalizeOn?: string | any` 🌐

Controla a capitalização automática do texto de entrada. (Opcional)

#### `autoCorrectOn: boolean` ✅

Se verdadeiro, habilita a correção automática do texto de entrada.

#### `keyboardType: string | any` ⌨️

Define o tipo de teclado a ser exibido. Pode ser "default", "numeric", "email-address", etc.

### Exemplo de Uso 🚀

`jsx`
`import { Input } from 'caminho/para/Input';`
`import { Eye, EyeOff } from 'lucide-react-native';`
`import React from 'react';`

`const ExampleComponent = () => {`
  `return (`
    `<Input`
      `icon={Eye} // Substitua por um ícone Lucide React Native desejado`
      `secureTextEntry={true}`
      `placeholder="Digite sua senha"`
      `autoCapitalizeOn="none"`
      `autoCorrectOn={false}`
      `keyboardType="default"`
    `/>`
  `);`
`};`

`export default ExampleComponent;`



