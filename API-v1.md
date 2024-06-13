# 🛡️ Auth

- Grupo: `/v1/auth`
- Exemplos: `/v1/auth/register`, `/v1/auth/login`, ...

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

## POST `/register`

### Body

```json
{
  "firstname": "string",
  "lastname": "string",
  "username": "string",
  "email": "string",
  "password": "string"
}
```

---

### Retorno

- Statuses possíveis: `200`, `400`, `401`, `500`

```json
{
  "message": "string",
  "token": "string"
}
```

```json
{
  "error": "string"
}
```

```json
{
  "error": {
    "string": "string"
  }
}
```

> O "error" pode ser um `Object` que contenha `chave`: `valor`. Onde `chave` é o campo que foi colocado incorretamente.

---

### Headers Obrigatórios

- Nenhum

## POST `/login`

### Body

```json
{
  "username": "string (opcional)",
  "email": "string (opcional)",
  "password": "string"
}
```

> NOTA: Caso não exista `username`, nem `email`, ocorrerá um erro.

---

### Retorno

- Statuses possíveis: `200`, `400`, `401`, `500`

```json
{
  "message": "string",
  "token": "string"
}
```

```json
{
  "error": "string"
}
```

```json
{
  "error": {
    "string": "string"
  }
}
```

> O "error" pode ser um `Object` que contenha `chave`: `valor`. Onde `chave` é o campo que foi colocado incorretamente.

---

### Headers Obrigatórios

- Nenhum

## PATCH `/update`

### Body

```json
{
  "firstname": "string (opcional)",
  "lastname": "string (opcional)",
  "username": "string (opcional)",
  "bio": "string (opcional)",
  "verified": "string (opcional)",
  "email": "string (opcional)",
  "password": "string (opcional)",
  "country": "string (opcional)",
  "language": "string (opcional)"
}
```

---

### Retorno

- Statuses possíveis: `200`, `400`, `401`, `500`

```json
{
  "message": "string"
}
```

```json
{
  "error": "string"
}
```

```json
{
  "error": {
    "string": "string"
  }
}
```

> O "error" pode ser um `Object` que contenha `chave`: `valor`. Onde `chave` é o campo que foi colocado incorretamente.

---

### Headers Obrigatórios

- Bearer/Authorization (Autenticação JWT)

## DELETE `/delete`

### Body

```text
Não é necessário um body.
```

---

### Retorno

- Statuses possíveis: `200`, `400`, `401`, `500`

```json
{
  "message": "string"
}
```

```json
{
  "error": "string"
}
```

```json
{
  "error": {
    "string": "string"
  }
}
```

> O "error" pode ser um `Object` que contenha `chave`: `valor`. Onde `chave` é o campo que foi colocado incorretamente.

---

### Headers Obrigatórios

- Bearer/Authorization (Autenticação JWT)

# 📄 Tipagem Copy-Paste

## Typescript

```ts
type RegisterBody = {
  firstname: string;
  lastname: string;
  username: string;
  email: string;
  password: string;
};

type LoginBody = {
  username: string | undefined;
  email: string | undefined;
  password: string;
};

type UpdateBody = {
  firstname: string | undefined;
  lastname: string | undefined;
  username: string | undefined;
  bio: string | undefined;
  verified: string | undefined;
  email: string | undefined;
  password: string | undefined;
  country: string | undefined;
  language: string | undefined;
};

type DeleteBody = {};

type Return = {
  readonly message: string | undefined;
  readonly token: string | undefined;
  readonly error: string | Record<string, string> | undefined;
};
```
