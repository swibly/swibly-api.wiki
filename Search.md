# 🔎 Search

Esta página é dedicada ao grupo de rotas responsável pela pesquisa genérica.

- Grupo: `/v1/search`
- Exemplos: `/v1/search/user`, ...

> [!WARNING]
> Isso não será explicado novamente: quando houver `tipo` (string, int etc.) na `chave`, tal será volátil.  
> Exemplo:
>
> ```jsonc
> {
>   // Aqui `"string"` será uma chave volátil (poderá mudar, não será fixo). Diferente de `0`, que será seu valor fixo.
>   "string": 0
> }
> ```
>
> Um equivalente em Typescript seria: `Record<string, 0>` que é o mesmo que `{ [x: string]: 0 }`

## GET `/user?name&page&perpage`

### Queries URL

- `:name`: `string` - Nome para ser pesquisado
- `:page`: `number` - Página atual
- `:perpage`: `number` - Quantidade de itens por página

### Retorno

- Statuses possíveis: `200`, `404`, `500`

```jsonc
{
  "data": [
    {
      "id": "number",
      "created_at": "date",
      "updated_at": "date",
      "firstname": "string",
      "lastname": "string",
      "username": "string",
      "bio": "string",
      "verified": "boolean",
      "xp": "number",
      "arkhoins": "number",
      "followers": "number",
      "following": "number",
      "notification": {
        "inapp": "1 ou -1", // 1 = True, -1 = False
        "email": "1 ou -1"
      },
      "show": {
        "profile": "1 ou -1",
        "image": "1 ou -1",
        "comments": "1 ou -1",
        "favorites": "1 ou -1",
        "projects": "1 ou -1",
        "components": "1 ou -1",
        "followers": "1 ou -1",
        "following": "1 ou -1",
        "inventory": -"1 ou -1",
        "formations": "1 ou -1"
      }
    }
  ],
  "total_records": "number",
  "total_pages": "number",
  "current_page": "number",
  "next_page": "number",
  "previous_page": "number"
}
```

```json
{
  "error": "string"
}
```

---

### Headers Obrigatórios

- Nenhum

# 📬️ Exemplo de Requisição

> [!CAUTION]
> Este exemplo NÃO deve ser usado em ambiente de produção devido à sua origem de demonstração e falta de tratamento de erros.

```ts
// Para este exemplo, utilizaremos o pacote `axios`
// que pode ser facilmente instalado via `npm`, `yarn`,
// `pnpm`, `bun` ou similar
//
// Exemplo: `bun i axios`
//
// A tipagem de dados se encontra na seção abaixo, desta Wiki: `RegisterBody`,
// `Return` etc.

import axios from "axios";

// Definimos uma URL base para todas as nossas operações posteriores
const baseURL = "https://api.swibly.com.br/v1/search";

const page = 1;
const perpage = 10;

async function searchUser(name: string): Promise<User[]> {
  try {
    // `axios.get` manda uma requisição GET para o URL com os parametros name,
    // page e perpage
    const response = await axios.get(`${baseURL}/user`, {
      params: { name, page, perpage },
    });

    const { data } = response.data as Return;

    // Retorno dos Usuários
    return data;
  } catch (e: any) {
    if (e.response.data.error) {
      // No mundo real teria uma maior atenção no tratamento de erros,
      // já que, o `e.data.error` pode retornar tanto uma string quanto um
      // objeto
      console.log(e.response.data.error);
    }

    return [];
  }
}

const users = await searchUser("André");

for (const user of users) {
  console.log(user.username);
}
```

# 📄 Tipagem Copy-Paste

```ts
type NumericalBoolean = 1 | -1;

type User = {
  id: number;
  created_at: Date;
  updated_at: Date;
  firstname: string;
  lastname: string;
  username: string;
  bio: string;
  verified: boolean;
  xp: number;
  arkhoins: number;
  followers: number;
  following: number;
  notification: {
    inapp: NumericalBoolean;
    email: NumericalBoolean;
  };
  show: {
    profile: NumericalBoolean;
    image: NumericalBoolean;
    comments: NumericalBoolean;
    favorites: NumericalBoolean;
    projects: NumericalBoolean;
    components: NumericalBoolean;
    followers: NumericalBoolean;
    following: NumericalBoolean;
    inventory: NumericalBoolean;
    formations: NumericalBoolean;
  };
};

type Return = {
  data: User[];
  total_records: number;
  total_pages: number;
  current_page: number;
  next_page: number;
  previous_page: number;
};
```
