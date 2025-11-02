# Configuração de Variáveis de Ambiente no Vercel

## 🔗 URL da Aplicação
**Production:** https://easy-open-chatkit-app.vercel.app/

## 📝 Variáveis de Ambiente Necessárias

Para que o AgentKit Amazing funcione corretamente no Vercel, você precisa configurar as seguintes variáveis de ambiente:

### 1. Via Dashboard do Vercel (Recomendado)

1. Acesse: https://vercel.com/dashboard
2. Selecione o projeto `easy-open-chatkit-app`
3. Vá em **Settings** → **Environment Variables**
4. Adicione as seguintes variáveis:

#### Produção (Production):
```
OPENAI_API_KEY=sk-sua-chave-api-aqui
NEXT_PUBLIC_CHATKIT_WORKFLOW_ID=wf_seu_workflow_id_aqui
```

#### Opcional:
```
CHATKIT_API_BASE=https://api.openai.com
```

5. Marque todas para **Production**, **Preview** e **Development**
6. Clique em **Save**
7. Vá em **Deployments** e faça um redeploy (ou apenas clique em "Redeploy")

### 2. Como Obter os Valores

#### OpenAI API Key
- Acesse: https://platform.openai.com/api-keys
- Crie uma nova API key OU use uma existente
- **IMPORTANTE:** A API key deve ser da **mesma organização e projeto** que o Agent Builder

#### ChatKit Workflow ID
- Acesse: https://platform.openai.com/agent-builder
- Crie ou selecione seu workflow
- Clique em **"Publish"**
- Copie o **Workflow ID** (começa com `wf_`)

### 3. Domain Allowlist (OBRIGATÓRIO)

Após configurar as variáveis de ambiente, você DEVE adicionar o domínio do Vercel:

1. Acesse: https://platform.openai.com/settings/organization/security/domain-allowlist
2. Adicione o domínio: `easy-open-chatkit-app.vercel.app`
3. Clique em **Save**

### 4. Domain Key (Opcional)

Se você recebeu uma domain key (como `domain_pk_6906b019d74c8190a407b54032be806107b960c501ade8bb`), ela pode ser usada para autenticação adicional. Consulte a documentação do OpenAI ChatKit para mais detalhes.

## ✅ Verificação

Após configurar tudo:

1. Acesse: https://easy-open-chatkit-app.vercel.app/
2. Você deve ver a interface do AgentKit Amazing
3. Digite uma mensagem no chat para testar

## 🐛 Troubleshooting

### "Missing OPENAI_API_KEY environment variable"
- Verifique se a variável está configurada no Vercel
- Faça um redeploy após adicionar variáveis

### "Missing workflow id"
- Verifique se `NEXT_PUBLIC_CHATKIT_WORKFLOW_ID` está configurada
- Certifique-se de que o workflow foi publicado no Agent Builder

### "Domain not allowed"
- Adicione o domínio em: https://platform.openai.com/settings/organization/security/domain-allowlist
- Aguarde alguns minutos para propagação

## 📚 Recursos

- [Documentação do ChatKit](https://platform.openai.com/docs/guides/chatkit)
- [Agent Builder](https://platform.openai.com/agent-builder)
- [Vercel Environment Variables](https://vercel.com/docs/projects/environment-variables)

