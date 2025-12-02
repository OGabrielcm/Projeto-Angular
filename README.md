# PowerZen Landing Page

Landing Page moderna e responsiva para a marca de bebida energética natural **PowerZen**.

## 🚀 Tecnologias

- **Angular 20.3** (versão mais recente)
- **JavaScript** (TypeScript configurado sem checagem estrita)
- **CSS3** com variáveis CSS customizadas
- **Componentes Standalone**
- **Angular Signals** para gerenciamento de estado

## 🎨 Design System

### Paleta de Cores

- **Verde Primário** (`#2D5A3D`) - Natureza e energia limpa
- **Verde Claro** (`#4A9D6B`) - Frescor
- **Verde Menta** (`#8FD9A8`) - Destaques
- **Cinza Escuro** (`#1A1A2E`) - Fundo principal
- **Branco** (`#F8FAFC`) - Texto principal

### Tipografia

- **Display**: Poppins (títulos e logo)
- **Body**: Inter (textos corridos)

## 📁 Estrutura do Projeto

```
src/app/
├── components/
│   ├── header/          # Navegação fixa com scroll suave
│   ├── hero/            # Seção principal com CTA
│   ├── steps/           # 3 passos de uso do produto
│   ├── faq/             # Perguntas frequentes (accordion)
│   └── footer/          # Links e informações de contato
├── app.ts               # Componente raiz
├── app.html             # Template principal
└── app.css              # Estilos do componente raiz
```

## ⚙️ Configuração JavaScript

O projeto foi configurado para usar JavaScript puro (sem tipagem estrita do TypeScript):

- `tsconfig.json` com `strict: false`
- Nenhuma interface ou tipagem explícita
- Decoradores do Angular funcionam normalmente

## 🛠️ Como Executar

### Instalação

```bash
npm install
```

### Desenvolvimento

```bash
npm start
```

A aplicação estará disponível em `http://localhost:4200`

### Build de Produção

```bash
npm run build
```

## 📱 Funcionalidades

### Header
- Navegação fixa que muda de aparência no scroll
- Links de navegação suave entre seções
- Logo com gradiente verde

### Hero
- Título principal com destaque
- Badges de características (100% Natural, Foco Intenso)
- Botões de CTA (Call-to-Action)
- Ilustração de lata com efeito glow animado

### Steps (Como Usar)
- 3 cards explicativos
- Animações no hover
- Conectores visuais entre os passos
- Totalmente responsivo

### FAQ
- Accordion expansível
- Animações suaves de abertura/fechamento
- CTA para contato ao final

### Footer
- Links rápidos para navegação
- Lista de produtos
- Informações de contato
- Links para redes sociais
- Copyright e créditos

## 📐 Responsividade

A landing page é totalmente responsiva com breakpoints:

- **Desktop**: > 968px
- **Tablet**: 641px - 968px
- **Mobile**: < 640px

## 👥 Créditos

Desenvolvido por **Júlia Caroline & Gabriel Cartaxo**

## 📄 Licença

© 2024 PowerZen. Todos os direitos reservados.
