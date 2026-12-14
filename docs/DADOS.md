# Dados e interoperabilidade

## Persistência

Chave do `localStorage`: `reis_bayerl_v1`. Os dados pertencem à origem do navegador (protocolo, domínio e porta). Uma mudança de domínio ou dispositivo exige exportar/importar o backup. Não há armazenamento no GitHub, requisições a serviços externos nem coleta de telemetria pelo código do app.

O formato do backup é JSON UTF-8, com identificador `schema: "reis-bayerl"` e `version: 1`.

## Estrutura

| Campo | Conteúdo |
|---|---|
| `project` | Nome, ciclo, início, duração, fases, critério, reunião e movimento. |
| `capsule` | Textos e datas inicial/final. |
| `profiles` | Cinco perfis, com IDs fixos `familia`, `antony`, `debora`, `estevao`, `alvaro`. |
| `profiles[].areas` | Objetos `id`, `name`, `desc`, `icon`. |
| `profiles[].weeks` | Mapa indexado pelo número da semana; cada semana possui `focus`, `tasks`, `review`, `done`, `completedAt`. |
| `tasks` | Objetos `id`, `text`, `done`. |
| `profiles[].rewards` | Lista ordenada de `type`, `name`, `desc`. |
| `profiles[].avatar` | Vazio para arte padrão ou imagem PNG/JPEG/WebP em data URL. |
| `ui` | Perfil e semana selecionados. |
| `exportedAt` | Momento de exportação, incluído no arquivo. |

Exemplo de uma semana dentro de `weeks`:

```json
{
  "1": {
    "focus": "Exemplo de foco semanal",
    "tasks": [{"id": "exemplo", "text": "Exemplo de meta", "done": false}],
    "review": "",
    "done": false,
    "completedAt": ""
  }
}
```

O exemplo é apenas documental. Não faz parte dos registros iniciais.

## Importação

O importador valida a versão, a presença dos cinco perfis, tipos de campo, datas, cores, imagens e limites. Identificadores internos de áreas e metas podem ser regenerados no carregamento. Campos desconhecidos são descartados. A importação só substitui o estado após confirmação do usuário. Não é uma fusão de backups.

O formato do Rastro possui `atividades`, `registros`, `contadores` e `planejamentoSemanal`. Não é o mesmo formato, e não se faz migração automática entre eles. O Rastro serviu apenas de referência técnica, conforme pedido.

## Privacidade

O código do aplicativo não envia dados pessoais para servidores. Contudo, o conteúdo padrão do site publicado e os arquivos incluídos no repositório podem ser acessíveis publicamente. O `localStorage` não é criptografado pelo app e não equivale a um cofre privado. Use um dispositivo protegido, não compartilhe backups e evite registrar informações sensíveis em computadores compartilhados.
