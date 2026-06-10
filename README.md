# FocoAula

Aplicativo para registro e gerenciamento de atividades academicas, com foco em uso mobile, PWA e armazenamento local no dispositivo.

O frontend foi desenvolvido com Vue 3, TypeScript, Vite, Vue Router, PWA e Capacitor para Android. O backend Nest.js ainda existe no projeto, mas a versao mobile atual funciona com armazenamento local no celular usando IndexedDB.

## Requisitos

Antes de rodar o projeto, instale:

- Node.js
- npm
- Android Studio
- JDK configurado para o Android Studio
- Android SDK instalado pelo Android Studio

## Instalar dependencias

Na raiz do projeto:

```bash
npm install
```

## Rodar no navegador

Na raiz do projeto:

```bash
npm run dev:frontend
```

Depois acesse a URL exibida no terminal, normalmente:

```text
http://localhost:5173
```

## Gerar os arquivos para Android

Sempre que alterar o frontend, rode os comandos abaixo antes de abrir ou compilar no Android Studio:

```bash
npm run build --workspace apps/frontend
```

```bash
cd apps/frontend
npx cap sync android
cd ../..
```

Esses comandos geram a pasta `dist` do frontend e sincronizam os arquivos web, icones e splash screen com o projeto Android.

## Abrir no Android Studio

Abra o Android Studio e escolha:

```text
File > Open
```

Selecione a pasta:

```text
apps/frontend/android
```

Aguarde o Android Studio sincronizar o Gradle. Quando terminar, voce pode executar o app em um emulador ou celular conectado.

## Rodar no emulador ou celular

No Android Studio:

1. Selecione um emulador Android ou conecte um celular com depuracao USB ativada.
2. Clique no botao `Run`.
3. O aplicativo sera instalado e aberto no dispositivo.

## Gerar APK

No Android Studio:

```text
Build > Build Bundle(s) / APK(s) > Build APK(s)
```

Ao finalizar, o Android Studio mostrara um link para localizar o APK gerado.

## Atualizar o APK depois de alterar o frontend

Quando fizer mudancas em `apps/frontend/src`, repita:

```bash
npm run android:sync
```

Depois volte para o Android Studio e rode ou gere o APK novamente.

## Quando as mudancas nao aparecerem no Android Studio

O Android Studio nao executa diretamente os arquivos de `apps/frontend/src`. Ele usa a versao compilada em `apps/frontend/dist`, que depois e copiada para o projeto Android pelo Capacitor.

Se alguma alteracao feita no frontend nao aparecer no emulador ou celular, rode na raiz do projeto:

```bash
npm run android:sync
```

Depois, no Android Studio, execute novamente o aplicativo com o botao `Run`.

Se ainda assim a versao antiga continuar aparecendo:

1. Pare o aplicativo no emulador ou celular.
2. Desinstale o app FocoAula do dispositivo.
3. No Android Studio, use `Build > Clean Project`.
4. Rode o app novamente.

Tambem e possivel abrir o projeto Android pelo terminal:

```bash
npm run android:open
```

## Backend

O backend Nest.js fica em:

```text
apps/backend
```

Para rodar:

```bash
npm run dev:backend
```

Na versao mobile atual, o aplicativo nao depende do backend para salvar os dados principais. As informacoes sao mantidas localmente no dispositivo.

## Observacoes importantes

- O app usa armazenamento local, entao cada instalacao/dispositivo tem seus proprios dados.
- Novas contas iniciam sem disciplinas, tarefas, eventos ou notas cadastradas.
- Para testar como PWA no navegador, rode o build e use o preview do Vite:

```bash
npm run build --workspace apps/frontend
npm run preview --workspace apps/frontend
```
