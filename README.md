# Teste de carga da API de Pets

Plano de teste em Apache JMeter para comparar dois modelos de geração de carga — **fechado** e **aberto** — usando operações de autenticação e gerenciamento de pets.

## API utilizada

A aplicação testada está no repositório [tiagotaq/api-de-pets](https://github.com/tiagotaq/api-de-pets). Ela não faz parte deste repositório: deve ser iniciada separadamente e estar acessível em `http://localhost:3000`.

## Pré-requisitos

- Apache JMeter **5.6.3**.
- Plugin do JMeter que disponibiliza o **Open Model Thread Group**, necessário para o modelo aberto.
- API em execução, com suporte a `POST /login`, `POST /pets` e `GET /pets`.
- Credenciais de teste válidas para o login configurado no plano.

## Fluxo do teste

O plano [`teste-carga-pets.jmx`](./teste-carga-pets.jmx) usa `localhost:3000` como endereço padrão e envia `Content-Type: application/json`.

Antes dos grupos de carga, o `setUp Thread Group` faz login com as credenciais de exemplo (`tiago` / `123456`), extrai o campo `token` da resposta JSON e o salva como propriedade global do JMeter. O fragmento `Fluxo Pets`, reutilizado pelos dois modelos, então:

1. Envia o token no cabeçalho `Authorization: Bearer ...`.
2. Cria um pet com nome único e tipo `dog`.
3. Lista os pets.

## Modelos de carga

Os modelos diferem na forma como iniciam o trabalho. No **modelo fechado**, o número de usuários é fixo e cada usuário só inicia a próxima iteração depois que a anterior termina. No **modelo aberto**, a taxa de chegada é definida por um cronograma, independentemente do tempo de resposta da API. Por isso, uma API lenta pode aumentar o número de execuções simultâneas no modelo aberto.

### Modelo fechado — concorrência fixa

O grupo `1 - Modelo Fechado` está configurado com:

- **10 usuários virtuais** simultâneos;
- **5 segundos** de subida de carga;
- **5 iterações** por usuário.

Cada iteração executa uma criação e uma listagem. Quando este grupo é executado sozinho, são até **50 chamadas a `POST /pets` e 50 chamadas a `GET /pets`**, além do login realizado pelo setup.

Esse modelo é útil para observar como a API se comporta sob um número constante de usuários que continuam trabalhando conforme as respostas chegam. A taxa de requisições não é fixa: ela tende a cair quando a API demora mais para responder.

### Modelo aberto — taxa de chegada programada

O grupo `2 - Modelo Aberto` controla a taxa de início de novas execuções do fluxo. O cronograma atual tem três fases:

| Fase | Cronograma | Comportamento |
|---|---|---|
| Subida | `rate(1/sec) random_arrivals(10 sec) rate(5/sec)` | Aumenta gradualmente de 1 para 5 chegadas por segundo ao longo de 10 segundos. |
| Sustentação | `rate(5/sec) random_arrivals(15 sec) rate(5/sec)` | Mantém 5 chegadas por segundo durante 15 segundos. |
| Descida | `rate(5/sec) random_arrivals(5 sec) rate(1/sec)` | Reduz gradualmente de 5 para 1 chegada por segundo ao longo de 5 segundos. |

`random_arrivals` distribui as chegadas aleatoriamente durante cada fase. A execução programada dura cerca de **30 segundos**; o total de requisições depende das chegadas geradas e da conclusão das execuções.

Esse modelo ajuda a avaliar a API diante de uma demanda definida por taxa, mesmo quando o tempo de resposta varia. Se o sistema não conseguir acompanhar a taxa de chegada, mais execuções podem ficar ativas ao mesmo tempo.

> **Atenção:** os dois grupos estão habilitados no plano. Para comparar os modelos isoladamente, desabilite um deles antes de executar. Se ambos permanecerem habilitados, os dois gerarão carga durante a mesma execução e os resultados não representarão uma comparação isolada.

## Como executar

### Pela interface do JMeter

1. Inicie a API em `http://localhost:3000` e confirme que as credenciais configuradas no plano são válidas.
2. Abra `teste-carga-pets.jmx` no JMeter.
3. Habilite somente o grupo que deseja testar: `1 - Modelo Fechado` ou `2 - Modelo Aberto`.
4. Execute o plano e consulte o relatório de resumo correspondente ao grupo.

### Pela linha de comando

Para executar em modo não interativo e salvar os resultados em JTL:

```powershell
jmeter -n -t .\teste-carga-pets.jmx -l .\resultados.jtl
```

Para gerar um relatório HTML a partir do arquivo JTL, use uma pasta de saída que ainda não exista:

```powershell
jmeter -g .\resultados.jtl -o .\relatorio-html
```

O comando executa todos os grupos habilitados no plano.

## Configuração e observações

- **Endereço da API:** altere `HTTP Request Defaults` no plano se a API não estiver em `localhost:3000`.
- **Credenciais:** atualize o corpo de `POST - Login` para usar credenciais válidas no ambiente.
- **Carga:** ajuste o número de usuários, o tempo de subida e as iterações no grupo fechado; altere o cronograma `schedule` no grupo aberto.
- **Token:** a resposta do login deve conter a propriedade JSON `token`.
- **Dados:** o fluxo cria pets e pode alterar os dados persistidos pela API. Execute os testes em um ambiente controlado.
