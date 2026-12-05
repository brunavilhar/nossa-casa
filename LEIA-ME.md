# Nossa Casa — app da casa para dois celulares

Finanças (lançamentos, contas fixas, orçamento por categoria), lista de compras compartilhada, metas de economia, planos com checklist, tarefas com repetição e agenda. Funciona no Android e no iPhone, e sincroniza entre vocês dois.

O app é um PWA: um site que se instala na tela inicial e abre como aplicativo, sem loja de apps e sem custo.

São 3 etapas, umas 15 minutos no total.

---

## Etapa 1 — Colocar o app na internet (grátis)

O app precisa estar num endereço `https://` para poder ser instalado. A forma mais simples:

**Netlify Drop**
1. Descompacte este zip num computador.
2. Acesse **app.netlify.com/drop** (crie uma conta grátis se pedir).
3. Arraste a **pasta inteira** com os arquivos para a página.
4. Você recebe um endereço como `https://nome-aleatorio.netlify.app`. Guarde-o.

Alternativas: GitHub Pages, Cloudflare Pages ou Firebase Hosting. Qualquer hospedagem de site estático funciona.

---

## Etapa 2 — Criar o banco de sincronização (grátis)

Sem isto o app funciona, mas cada celular guarda os dados só nele. Com isto, o que um adiciona aparece no outro em segundos.

1. Acesse **console.firebase.google.com** com uma conta Google e clique em **Criar um projeto** (pode desativar o Google Analytics).
2. No menu esquerdo: **Build → Realtime Database → Criar banco de dados**. Escolha qualquer região e inicie em **modo bloqueado**.
3. Abra a aba **Regras**, apague o conteúdo e cole isto, depois clique em **Publicar**:

```json
{
  "rules": {
    "casas": {
      "$code": { ".read": true, ".write": true }
    }
  }
}
```

4. Volte à aba **Dados** e copie o endereço que aparece no topo, parecido com `https://seu-projeto-default-rtdb.firebaseio.com`.

**Sobre segurança:** nessa configuração, quem sabe o *código secreto da casa* consegue ler e escrever os dados. Por isso o app gera um código longo e aleatório. Não compartilhem esse código com ninguém e evitem guardar aqui senhas ou números de cartão. A lista de quem pode listar as casas fica bloqueada: sem o código, ninguém enxerga nada.

---

## Etapa 3 — Instalar e conectar os dois celulares

### No celular 1
1. Abra o endereço do app (Etapa 1) no **Chrome** (Android) ou **Safari** (iPhone).
2. **Instalar:**
   - Android: menu ⋮ do Chrome → **Instalar app** (ou *Adicionar à tela inicial*).
   - iPhone: botão Compartilhar → **Adicionar à Tela de Início**.
3. Abra o app pelo ícone. Na primeira vez ele pede os nomes de vocês e quem está usando este celular.
4. Em **Sincronização**, cole o endereço do Firebase (Etapa 2, passo 4) e toque em **Gerar código**. Toque em **Salvar**. A bolinha ao lado da engrenagem fica verde quando está sincronizado.

### No celular 2
- **Android:** no celular 1 vá em ⚙️ → **Copiar link p/ o outro celular**, envie por WhatsApp e abra o link no Chrome. Ele se configura sozinho (já como o segundo nome). Depois instale pelo menu do Chrome.
- **iPhone:** o app instalado na tela inicial guarda dados separados do Safari. Então primeiro **instale** (Compartilhar → Adicionar à Tela de Início), abra pelo ícone, vá em ⚙️, escolha "Este celular é de… Nome 2" e digite o mesmo endereço do Firebase e o mesmo código do celular 1. Depois de salvar, tudo aparece.

---

## Como usar

- **Início:** saldo do mês, contas a vencer, suas tarefas, próximos compromissos e metas.
- **Finanças:** use o **+** para lançar receitas e despesas. Em *Contas fixas* cadastre aluguel, luz, internet etc.; tocar em **Pagar** já lança a despesa. Em *Orçamento* defina um limite por categoria.
- **Análise** (dentro de Finanças): compara os gastos mês a mês, por tipo (luz, água, açaí…) ou por cartão, nos últimos 3, 6 ou 12 meses. Toque num tipo para ver só ele no gráfico. A tabela mostra a variação do último mês e o app destaca a maior alta e a maior queda.
- **Tipos de gasto:** já vêm Luz, Água, Gás, Internet, Telefone, Condomínio, Combustível, Lanches e açaí e outros. Em *Orçamento → Criar ou remover categorias* vocês criam as próprias (ex.: Academia). Elas sincronizam entre os celulares.
- **Cartões:** cadastre cada cartão (nome, limite, dia de fechamento e de vencimento). Ao lançar um gasto, escolha o campo **Pago com**. Na aba Cartões vocês veem a fatura de cada mês, o gasto por tipo dentro do cartão e a lista de compras. Compras feitas depois do dia de fechamento entram na fatura do mês seguinte. A tela inicial mostra as faturas do mês.
- **Compras:** digite o item e a seção. Marque no mercado; ao terminar, **Finalizar compra** registra o total como gasto de Mercado.
- **Planos:** metas de economia com quanto falta por mês, e planos/projetos com checklist.
- **Casa:** tarefas por pessoa, com repetição diária, semanal ou mensal, e agenda de compromissos.

## Bom saber

- Funciona sem internet. O que vocês fizerem offline sincroniza quando voltar a conexão.
- Se os dois editarem o *mesmo item* ao mesmo tempo, vale a última alteração.
- O app não envia notificações no celular. Os vencimentos e tarefas atrasadas aparecem em destaque na tela inicial.
- **Backup:** ⚙️ → Exportar baixa um arquivo com todos os dados; Importar restaura.
- **Atualizar o app:** substitua os arquivos na hospedagem e, no `sw.js`, troque o número em `nossa-casa-v2` (para `v3`, `v4` e assim por diante) para os celulares pegarem a versão nova.

## Arquivos

`index.html` (o app inteiro), `manifest.json` e `sw.js` (instalação e uso offline) e os três ícones `.png`.
