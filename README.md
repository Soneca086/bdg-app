# BDG — Banco de Dados Geodésicos

Aplicativo mobile em React Native e Expo para consultar estações geodésicas do IBGE, localizar estações próximas pelo GPS e consultar o histórico armazenado no backend Node.js.

## Funcionalidades

- Início: busca por proximidade e ordenação por distância.
- Explorar: consulta por estado e filtro por tipo de estação.
- Detalhes: informações da estação e abertura no mapa.
- Histórico: consulta dos registros armazenados no backend.

## Requisitos

- Node.js e npm compatíveis com a versão do Expo declarada em `package.json`.
- Celular com Expo Go compatível ou emulador Android/iOS configurado.
- Internet para consultar o IBGE e permissão de localização.
- Backend BDG em execução para salvar e consultar o histórico.

## Instalação e execução

Extraia os dois projetos em pastas separadas. No terminal do backend, execute `npm install` e depois `npm start` e mantenha-o aberto. No Windows, use `ipconfig` para descobrir o IPv4 do computador. Edite `src/config.js` no aplicativo:

```js
export const BACKEND_URL = 'http://192.168.0.10:3000';
```

Substitua o IP de exemplo pelo real. O celular e o computador devem estar na mesma rede. Na pasta do aplicativo, execute:

```bash
npm ci
npm start
```

Escaneie o QR code com o Expo Go compatível ou use `npm run android` / `npm run ios` com o ambiente correspondente configurado. O simulador iOS requer macOS.

## Organização

| Caminho | Responsabilidade |
|---|---|
| `App.js` | Navegação principal |
| `src` | Código-fonte e configurações |
| `components` | Componentes reutilizáveis |
| `screens` | Telas |
| `hooks` | Geolocalização |
| `services` | Comunicação HTTP e APIs |
| `utils` | Distância e formatação |
| `docs` | Documentação técnica |

## Integrações

- [API BDG do IBGE](https://servicodados.ibge.gov.br/api/docs/bdg?versao=1).
- API de Localidades do IBGE para listar estados.
- Backend próprio: `POST /localizacoes` e `GET /localizacoes`.

## Verificação manual

1. Abra o aplicativo e conceda a permissão de localização.
2. Busque estações próximas e abra os detalhes de uma estação.
3. Consulte estações por estado na aba Explorar.
4. Confira se a consulta foi registrada no Histórico com o backend ligado.
5. Teste a interface com GPS desativado ou backend desligado e confira as mensagens de erro.

Se o histórico não carregar, confira o IP, a porta 3000, o firewall e a rede Wi-Fi. Se a API do IBGE falhar, verifique a conexão e tente novamente.

## Privacidade

O backend armazena coordenadas e dados da estação em JSON. Use apenas em ambiente de desenvolvimento confiável; não publique registros reais nem exponha o servidor sem autenticação e proteção de transporte.

## Recuperação de falhas do IBGE

A busca por proximidade tenta até 20, 10 e 5 estações por raio, com intervalo de 600 ms após erros HTTP 5xx. Se necessário, consulta raios menores (50, 25 e 10 km, abaixo do solicitado). A tela informa o raio efetivo e avisa quando a lista pode estar incompleta. O backend permanece inalterado.

## Download do código-fonte

Baixe e extraia o arquivo [`bdg-app-final.zip`](bdg-app-final.zip) disponível neste repositório. Os caminhos da estrutura acima referem-se ao conteúdo extraído.
