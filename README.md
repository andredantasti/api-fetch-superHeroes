# 🦸‍♂️ API Fetch SuperHeroes

Aplicação web que consome uma API de super-heróis utilizando JavaScript + Fetch API, exibindo informações como nome, imagem e atributos dos personagens.

# 📸 Preview
<!-- Coloque aqui o GIF da aplicação -->

# 🚀 Funcionalidades
- 🔍 Buscar heróis pelo nome
- 📊 Exibir informações detalhadas:
  Nome
  Imagem
  Poderes
  Biografia
-⚡ Consumo de API em tempo real
-📱 Interface simples e responsiva

# 🛠️ Tecnologias Utilizadas
 - HTML5
 - CSS3
 - JavaScript (ES6+)
 - Fetch API
 - API de Super-Heróis

A aplicação consome dados de uma API pública que fornece informações completas sobre personagens, incluindo estatísticas e biografia
---

# 📦 Como rodar o projeto
#Clone o repositório
git clone https://github.com/andredantasti/api-fetch-superHeroes.git

#Acesse a pasta
cd api-fetch-superHeroes

#Abra o index.html no navegador

#🌐 Como funciona o Fetch

A aplicação utiliza o fetch() para buscar dados da API:

fetch("https://superheroapi.com/api.php/SEU_TOKEN/search/batman")
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error(error));

Esse método faz requisições HTTP e retorna uma Promise com os dados da API

# 📁 Estrutura do Projeto
📦 api-fetch-superHeroes
 ┣ 📂 assets
 ┣ 📂 css
 ┣ 📂 js
 ┣ 📜 index.html
 ┗ 📜 README.md


# 📚 Aprendizados
- Como consumir APIs REST
- Trabalhar com Promises e dados assíncronos
 - Manipulação de DOM com JavaScript
- Tratamento de erros com .catch()

# 📌 Melhorias futuras
 - Adicionar loading spinner
 - Melhorar UI/UX
 - Implementar paginação
 - Favoritar heróis
 - Deploy online


# 🤝 Contribuição

Contribuições são bem-vindas!

#Fork o projeto
#Crie uma branch
git checkout -b minha-feature

#Commit
git commit -m "feat: minha melhoria"

#Push
git push origin minha-feature

## 📄 Licença

Este projeto está sob a licença MIT.

## 👨‍💻 Autor

Feito por André Dantas 🚀