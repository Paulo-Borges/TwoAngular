# TwoAngular 🚀

Aplicação frontend desenvolvida em **Angular 17** focada em autenticação e interface de login moderna e reutilizável.

## 📌 Sobre o Projeto

O **TwoAngular** é uma aplicação web construída utilizando componentes _standalone_ do Angular 17. O projeto inclui um layout reutilizável de autenticação, componentes customizados para formulários utilizando `ControlValueAccessor` e integração com serviço de autenticação HTTP.

## 🛠️ Tecnologias e Recursos

- **Angular 17** (Standalone Components)
- **Reactive Forms** (`FormGroup`, `FormControl`, `Validators`)
- **ControlValueAccessor** (para o componente de input reutilizável `PrimaryInputComponent`)
- **Angular Router**
- **HttpClient** e **RxJS**
- **SASS / SCSS** para estilização

## 📂 Estrutura do Projeto

```
src/
├── app/
│   ├── components/
│   │   ├── default-login/       # Componente de layout reutilizável para Login/SignUp
│   │   └── primary-input/       # Componente customizado de input integrado com Reactive Forms
│   ├── pages/
│   │   └── login/               # Página de Login
│   ├── services/
│   │   └── login.service.ts     # Serviço de autenticação HTTP
│   ├── types/
│   │   └── login-response.type.ts
│   ├── app.component.ts
│   ├── app.config.ts            # Configurações de provedores (Rotas, HttpClient, etc.)
│   └── app.routes.ts            # Mapeamento de rotas
├── assets/                       # Ícones e imagens
└── styles.scss                   # Estilos globais
```

## 🚀 Como Executar o Projeto

1. **Instalar as dependências:**

   ```bash
   npm install
   ```

2. **Iniciar o servidor de desenvolvimento:**

   ```bash
   npm start
   # ou
   ng serve
   ```

3. **Acessar a aplicação:**
   Navegue para `http://localhost:4200/login`.

## 📜 Scripts Disponíveis

- `npm start` / `ng serve`: Inicia o servidor local de desenvolvimento.
- `npm run build` / `ng build`: Compila o projeto para produção na pasta `dist/`.
- `npm test` / `ng test`: Executa os testes unitários via Karma.
