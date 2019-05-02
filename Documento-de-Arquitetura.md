|Data|Versão|Descrição|Autor|
|----|------|---------|-----|
|03/04/2019|0.1|Criação do documento|Lucas Lopes, Matheus Clemente, Pedro Daniel|
|03/04/2019|0.2|Adição do tópico 1|Lucas Lopes, Matheus Clemente, Pedro Daniel|
|06/04/2019|0.3|Adição dos tópicos 2 e 3|Lucas Lopes, Matheus Clemente, Pedro Daniel|

---

## Documento de Arquitetura

### 1. Introdução                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               

#### 1.1. Finalidade

<p>
Este documento tem como objetivo esclarecer as decisões arquiteturais e os frameworks utilizados para o desenvolvimento da aplicação StreamUs.
</p>


#### 1.2. Escopo

<p>
Neste documento serão retratados o modelo arquitetural implementado, descrição e utilização de frameworks que compõe o projeto StreamUs, aplicativo híbrido que permite o compartilhamento de filas de reprodução do spotify por meio de uma conexão sem fio.
</p>


#### 1.3. Definições, acrônimos e abreviações


|Sigla|Significado|
|----|------|
|HTML|Hypertext Markup Language (Linguagem de Marcação de Hipertexto)|
|HTTP|Hypertext Transfer Protocol (Protocolo de Transferência de Hipertexto)|
|API|Application Programming Interface (Interface de Programação de Aplicações)|
|AQL|Annotation Query Language (Linguagem de Consulta de Anotações)|


#### 1.4. Referências

Microsserviços em poucas palavras. ThoughtWorks. Disponível em: (https://goo.gl/AQNy6p). Acesso em: 28 de março de 2018.


#### 1.5. Visão geral

<p>
O presente documento faz o detalhamento e descrição de características da arquitetura escolhidas pela equipe. Estaremos descrevendo o padrão de arquitetura de Microserviços e APIs GraphQL, assim como detalhando o funcionamento da comunicação entre os microserviços e a representação dos dados.
</p>


### 2. Representação da arquitetura
#### 2.1 Diagrama de relações
![Arquitetura do sistema](https://i.imgur.com/yO7jJAi.png)
#### 2.2 NodeJS v8
<p>
O NodeJS é  uma plataforma de desenvolvimento javascript  construida sobre a engine V8 do Google, atuando em server-side  baseado em eventos assíncronos que permite sua escalabilidade e  suas ações em tempo real.
</p>

#### 2.2.1 ExpressJS
<p>
Um framework utilizado para o criação de APIs, roteamento e middlewares para aplicações em NodeJS.
</p>

#### 2.3 Spotify API
<p>
A API  para comunicação e interação com os serviços do Spotify

</p>

#### 2.4 React Native Web

<p>
Um framework que possibilita a execução de componentes e APIs React Native na Web usando o React DOM, O React Native permite criar aplicativos movéis usando apenas Javascript, usando o mesmo design que o React, o React Native permite compor uma rica interface de usuário móvel usando componentes declara

</p>

#### 2.5 ArangoDB

<p>

<p>
É um sistema nativo de banco de dados multi-modelo NoSQL, ele suporta três modelos de dados com um núcleo de banco de dados e uma linguagem de consulta AQL.
</p>

#### 2.6 Docker

<p>
Uma tecnologia de reprodução do ambiente necessário para execução a aplicação, não sendo uma virtualização mas um container com a arquitetura e  os requisitos  necessá. 
<p>

##### 2.6.1 Docker Compose

<p>
Uma ferramenta da tecnologia Docker inc utilizada para definição e execução de múltiplos containeres.
<p>

### 3. Metas e restrições da arquitetura

#### 3.1. Definição arquitetural das tecnologias utilizadas

<p>
O cliente, via aplicativo móvel ou web, acessará nossa aplicação feita em React Native Web, que fará requisições à API GraphQL desenvolvida em Node do StreamUs. Essa API fará requisições para a API do Spotify e armazenará os dados em um banco de dados ArangoDB.
<p>

#### 3.2. Arquitetura de Microserviços
<p>A arquitetura de microsserviços se difere do sistema monolítico devido sua abordagem que separa uma aplicação única em pequenos serviços independentes. Os serviços se comunicam entre si diretamentes, possuindo assim, vantagens como a capacidade de se trabalhar em diferentes linguagens, deixar a manutenção do código mais fácil de ser executada, por exemplo.
</p>

Veja mais em: [Microservice](https://github.com/fga-eps-mds/2019.1-MindsY/wiki/Microservice)

#### 3.3 Restrições da arquitetura

<p>

 - iOS 9.0 ou superior;
 - Android 4.1 ou superior;
 - Navegadores web: Chrome, Firefox, Edge, Safari 7+, IE 11+;
 </p>

### 4. Visão lógica
![Visão Lógica](https://i.imgur.com/t9Vf6b9.png)

### 5. Visão de dados
```javascript 
{
  "collections": {
    "user": {
      "_id": "document_id",
      "email": "user_email_spotify",
      "user_id": "user_id_spotify",
      "account_type": "free|premium"
    },
    "room": {
      "_id": "document_id",
      "name": "room_name",
      "permissions": "public, private or only invited"
    },
    "playlist": {
      "_id": "document_id",
      "name": "playlist_name",
      "description": "playlist_description",
      "uri": "uri of spotify"
    },
    "music": {
      "_id": "document_id",
      "name": "music_name",
      "author": "music_author",
      "duration": "music_duration",
      "genre": "music_genre",
      "uri": "uri of spotify"
    }
  },
  "edges": {
    "users_invite": {
      "_from": "users._id",
      "_to": "users._id"
    },
    "users_friends": {
      "_from": "user._id",
      "_to": "users._id"
    },
    "invite_room": {
      "_from": "users_invite._id",
      "_to": "room._id"
    },
    "users_room": {
      "_from": "user._id",
      "_to": "room._id",
      "type": "owner|following"
    },
    "room_playlist": {
      "_from": "room._id",
      "_to": "playlist._id"
    },
    "users_playlist": {
      "_from": "user._id",
      "_to": "playlist._id",
      "type": "owner|following"
    },
    "music_playlist": {
      "_from": "music._id",
      "_to": "playlist._id",
      "like": "ratting for decide the position of music",
      "unlike": "ratting for decide the position of music"
    }
  }
}
```