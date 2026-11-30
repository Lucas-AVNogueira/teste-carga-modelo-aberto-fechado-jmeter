# Teste de carga da API Pets com JMeter

Plano de teste JMeter para exercitar uma API de pets usando os modelos de carga fechado e aberto. O arquivo do plano é [`teste-carga-pets.jmx.jmx`](./teste-carga-pets.jmx.jmx).

## API utilizada

A API testada está no repositório [tiagotaq/api-de-pets](https://github.com/tiagotaq/api-de-pets). Ela não está incluída neste projeto: clone e execute a API separadamente, configurada para estar disponível em `http://localhost:3000`.

## Pré-requisitos

- Apache JMeter **5.6.3**.
- Plugin do JMeter que fornece o **Open Model Thread Group** (necessário para executar o modelo aberto).
- API Pets em execução e acessível em `http://localhost:3000` (veja [API utilizada](#api-utilizada)).
- A API deve aceitar `POST /login`, `POST /pets` e `GET /pets`.

## O que o plano executa

O plano define `localhost:3000` como padrão para as requisições HTTP e envia `Content-Type: application/json`.

1. O grupo `setUp Thread Group` faz uma chamada de login com o usuário `tiago` e a senha `123456`.
2. O token da resposta JSON (`$.token`) é guardado como propriedade global do JMeter.
3. O fragmento `Fluxo Pets` envia o token no cabeçalho `Authorization: Bearer ...`, cria um pet com nome único e tipo `dog`, e lista os pets.
4. Os grupos de carga fechado e aberto reutilizam esse fluxo. Cada grupo tem seu próprio relatório de resumo.

### Modelo fechado

O grupo `1 - Modelo Fechado` está configurado com **10 usuários virtuais**, subida de carga de **5 segundos** e **5 iterações** por usuário. Cada iteração executa a criação e a listagem de pets; portanto, quando executado sozinho, o cenário realiza 50 chamadas a cada endpoint do fluxo, além do login do setup.

### Modelo aberto

O grupo `2 - Modelo Aberto` usa o cronograma de chegadas configurado no plano:

```text
rate(1/sec) random_arrivals(10 sec) rate(5/sec)
rate(5/sec) random_arrivals(15 sec) rate(5/sec)
rate(5/sec) random_arrivals(5 sec) rate(1/sec)
```

Esse modelo controla a taxa de chegada de novas execuções do fluxo, em vez de manter um número fixo de usuários. O total de requisições depende das chegadas produzidas durante a execução.

## Como executar

### Pela interface do JMeter

1. Inicie a API em `http://localhost:3000` e confirme que as credenciais de exemplo são válidas.
2. Abra `teste-carga-pets.jmx.jmx` no JMeter.
3. Para comparar os modelos separadamente, habilite apenas um dos grupos (`1 - Modelo Fechado` ou `2 - Modelo Aberto`) e execute o plano.
4. Consulte o `Relatório - Modelo Fechado` ou `Relatório - Modelo Aberto` correspondente.

Os dois grupos estão habilitados no arquivo. Se executar o plano sem desabilitar nenhum, ambos podem gerar carga durante a mesma execução, o que afeta a comparação.

### Pela linha de comando

Exemplo de execução não interativa:

```powershell
jmeter -n -t .\teste-carga-pets.jmx.jmx -l .\resultados.jtl
```

O comando executa os grupos habilitados no plano. O arquivo JTL é salvo no caminho indicado; para produzir relatórios HTML, use uma pasta de saída que ainda não exista:

```powershell
jmeter -g .\resultados.jtl -o .\relatorio-html
```

## Configuração

- **Endereço da API:** altere o elemento `HTTP Request Defaults` no plano se a API não estiver em `localhost:3000`.
- **Credenciais:** atualize o corpo da requisição `POST - Login` para corresponder ao ambiente.
- **Carga:** ajuste usuários, duração e iterações no grupo fechado; altere o cronograma `schedule` no grupo aberto.
- **Autorização:** o plano espera que o login retorne um JSON com a propriedade `token`.

Use um ambiente de teste controlado. As requisições criam registros de pets e podem alterar os dados persistidos pela API.
