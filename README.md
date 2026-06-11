# 🌿 Fitoteia: Plataforma Botânica Interativa

## 📖 Sobre o Projeto

A **Fitoteia** é um projeto de Iniciação Científica desenvolvido no curso de Análise e Desenvolvimento de Sistemas (ADS) da Fatec Botucatu .

O objetivo central desta plataforma é transformar o conhecimento botânico acadêmico em uma solução digital Open Source e de utilidade pública. O sistema atua como uma "enciclopédia" moderna e acessível, fornecendo informações estruturadas, seguras e curadas sobre plantas e ervas medicinais .

Com um design inspirado no conceito de "Boticário Moderno" e paletas orgânicas, a plataforma visa democratizar o acesso a terapias herbais de forma segura, unindo tradição e rigor técnico.

## 🚀 Funcionalidades Planejadas (MVP)

A arquitetura de dados relacional e a interface estão sendo desenhadas para oferecer a melhor experiência :

- **Enciclopédia de Ervas:** Catálogo completo contendo nomes, benefícios, malefícios, contraindicações, referências e dados taxonômicos (Família, Gênero, Clima) .
- **Extrações e Receitas:** Guias estruturados relacionando os métodos de preparo de cada erva .
- **Busca por Sintomas:** Relacionamento entre os sintomas do usuário e as ervas recomendadas .
- **Guia de Inteligência Artificial (Gemini RAG):** Um assistente contextual que responde dúvidas sobre botânica com base nos dados do site, equipado com regras estritas de escopo e filtros de custo .
- **Painel Administrativo:** Área restrita para gestão de conteúdo da plataforma .

## 🛠️ Tecnologias Utilizadas

- **Front-end & Framework:** Next.js (App Router) estilizado com CSS puro.
- **Hospedagem:** Vercel .
- **Autenticação:** Firebase Authentication (Painel Admin) .
- **Banco de Dados & Mídia:** Firestore (estruturação JSON relacional) e Firebase Storage com compressão de imagens.
- **Integração IA:** Google Gemini API com arquitetura RAG (Retrieval-Augmented Generation) .

## 🌿 Design e Interface

O desenvolvimento visual foca em usabilidade, com microinterações fluidas e responsividade. Utilizamos uma paleta de cores terrosas, com fundos _off-white/papiro_ e elementos em verde musgo/sálvia, aliados a tipografias serifadas clássicas e fontes sem serifa para garantir máxima escaneabilidade. Além disso, a plataforma é otimizada com tags _Open Graph_ dinâmicas para compartilhamento rico em redes sociais .

## 🔮 Evolução Futura (Pós-MVP)

- Implementação de acessibilidade avançada (a11y) .
- Aba de comentários da comunidade .
- Sistema de submissão de receitas de chás pelos usuários .

---

**Aviso de Segurança e Isenção de Responsabilidade:** O uso das informações botânicas fornecidas não substitui aconselhamento médico profissional. As respostas geradas pela IA podem conter dados externos à curadoria da plataforma e estão sujeitas a validação .

_Projeto desenvolvido por Manuel Gomes de Ornelas Neto - Fatec Botucatu_
