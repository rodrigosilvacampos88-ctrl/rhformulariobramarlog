# Formulário de Vivência - Sistema Completo

Sistema de formulário online para cadastro de vivência prática de candidatos, com armazenamento automático e painel administrativo.

## ✨ Funcionalidades

- ✅ Formulário completo com todas as seções solicitadas
- ✅ **Dois modos de armazenamento** (alternáveis):
  - **Local**: Dados salvos no navegador (instantâneo, sem configuração)
  - **Nuvem**: Sincronização online via JSONBin.io
- ✅ Painel administrativo com autenticação
- ✅ Visualização detalhada das respostas
- ✅ Filtros e busca avançada
- ✅ Exportação para CSV (Excel)
- ✅ Estatísticas em tempo real
- ✅ Exclusão de formulários
- ✅ Design responsivo e moderno

## 🚀 Como usar (SEM CONFIGURAÇÃO!)

### Opção 1: Local (Recomendado para testes rápidos)
1. Abra o arquivo `index.html` no navegador
2. Preencha e envie o formulário
3. Os dados são salvos automaticamente no navegador
4. Acesse `admin.html` para ver as respostas (senha: `admin123`)

### Opção 2: Publicar no GitHub Pages (Recomendado)

1. **Crie um repositório no GitHub**
   - Acesse github.com e crie novo repositório
   - Nomeie como "formulario-vivencia"

2. **Envie os arquivos**
   ```bash
   # Ou simplesmente arraste os arquivos na interface do GitHub
   ```

3. **Ative o GitHub Pages**
   - Vá em "Settings" → "Pages"
   - Source: "Deploy from a branch"
   - Branch: "main", Folder: "/ (root)"
   - Clique "Save"

4. **Pronto!** Acesse:
   - Formulário: `https://seuusuario.github.io/formulario-vivencia/`
   - Admin: `https://seuusuario.github.io/formulario-vivencia/admin.html`

## 📊 Modos de Armazenamento

### Modo Local (Padrão)
- ✅ Funciona instantaneamente
- ✅ Sem necessidade de internet após carregar
- ❌ Dados ficam apenas no navegador atual
- ❌ Não sincroniza entre dispositivos

### Modo Nuvem
- ✅ Sincroniza entre todos os dispositivos
- ✅ Dados persistem mesmo limpando o navegador
- ⚠️ Requer conexão com internet
- ⚠️ Precisa configurar JSONBin.io (veja abaixo)

## 🔧 Configurar Modo Nuvem (JSONBin.io)

Para ativar a sincronização em nuvem:

1. Acesse [jsonbin.io](https://jsonbin.io)
2. Crie uma conta gratuita
3. Clique em "New Bin"
4. Cole este conteúdo inicial:
   ```json
   {
     "formularios": []
   }
   ```
5. Salve e copie o "Access URL"
6. No arquivo `index.html` e `admin.html`, substitua:
   ```javascript
   const JSONBIN_URL = 'URL_DO_SEU_BIN';
   const JSONBIN_KEY = 'SUA_MASTER_KEY';
   ```
7. Pronto! Clique em "Mudar Modo" para alternar para nuvem

## 🔐 Acesso Administrativo

- **Senha padrão**: `admin123`
- Para alterar, edite a linha no `admin.html`:
  ```javascript
  const SENHA_ADMIN = 'sua_nova_senha';
  ```

## 📁 Estrutura do Projeto

```
/
├── index.html      # Formulário do candidato
├── admin.html      # Painel administrativo
└── README.md       # Este arquivo
```

## 📋 Campos do Formulário

| Seção | Campos |
|-------|--------|
| **Info. Gerais** | Nome, Vaga, Data da Vivência, Horário |
| **1. Deslocamento** | Distância, Tempo, Transporte, Horários, Viabilidade |
| **2. Demanda** | Percepção da demanda, Alinhamento, Identificação |
| **3. Equipe** | Percepção da equipe, Imagina trabalhando |
| **4. Alinhamento** | Salário, Desejo de seguir, Momento profissional |
| **Assinatura** | Nome completo, Data |

## 📤 Exportar Dados

No painel administrativo:
1. Clique em "📊 Exportar CSV"
2. O arquivo será baixado automaticamente
3. Abra no Excel ou Google Planilhas

## 🎨 Personalização

### Cores
Edite o CSS nos arquivos HTML:
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

### Campos
Para adicionar campos, edite o HTML e o JavaScript de coleta de dados.

## 🆘 Suporte

**Problemas comuns:**

1. **Dados não aparecem no admin**
   - Verifique se está usando o mesmo modo (Local/Nuvem)
   - Clique em "🔄 Atualizar"

2. **Erro no modo nuvem**
   - Verifique se a URL e KEY do JSONBin estão corretas
   - O bin deve estar configurado como "Public"

3. **Esqueci a senha do admin**
   - Abra o console do navegador (F12)
   - Digite: `localStorage.removeItem('adminLogado')`
   - Recarregue a página

## 📄 Licença

Sistema de uso livre para fins corporativos internos.
