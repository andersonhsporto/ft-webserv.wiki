# Protocolo HTTP

O HTTP (Protocolo de Transferência de Hipertexto) é o principal protocolo para a comunicação na web. É um protocolo solicitação-resposta sem estado, o que significa que cada mensagem de solicitação enviada de um cliente contém todas as informações necessárias para o servidor completar o processamento da solicitação. O protocolo é simples, mas poderoso, e permite a entrega de conteúdo dinâmico, streaming de mídia e comunicação segura com sites da web.

# Características do Protocolo HTTP

- É um protocolo **solicitação-resposta** sem estado.
- Oferece suporte para a entrega de conteúdo **dinâmico**, streaming de mídia e comunicação segura com websites.
- É extensível por meio de **cabeçalhos**, cookies, tokens de autenticação e autorização.
- Suporta transmissões de dados **bidirecionais**. 
- Suporta **definição de métodos** (GET, POST, PUT, DELETE etc) para transferência de dados.

# Mensagem HTTP

A mensagem HTTP é composta por um cabeçalho e por um corpo. O cabeçalho contém as informações necessárias para o servidor processar a solicitação, e o corpo contém os dados que acompanham a mensagem.

Exemplo de resposta
```
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_14_6) 
Accept: */*
```