# Site Compra Que Rende — guia para editar (Codex / IA)

Site: https://compraquerende.com.br
Este repositório **é** o site no ar. Tudo que entra na branch `main` é publicado sozinho pelo GitHub Pages em cerca de 1 minuto. Não existe servidor, banco de dados nem painel: são arquivos estáticos (HTML, CSS, JS e dois JSON).

## Onde fica cada coisa

| Quero mudar… | Arquivo |
|---|---|
| Textos do site (títulos, frases, botões, FAQ, rodapé, WhatsApp, links de telemedicina) | `api/conteudo.json` |
| Cursos: nome, preço, descrição, capa, link de compra, ordem, tarja | `api/produtos.json` |
| Imagens (capas, logo) | `assets/img/` (capas dos cursos próprios em `assets/img/cursos/`) |
| Visual (cores, tamanhos, celular) | `assets/css/style.css` |
| Estrutura das páginas | `index.html`, `produtos.html`, `produto.html`, `contato.html` |
| Lógica (como os cards e páginas são montados) | `assets/js/app.js`, `assets/js/api.js`, `assets/js/data.js`, `assets/js/conteudo.js` |

**Prefira sempre mudar o JSON** em vez de mexer no HTML/JS. Quase todo texto do site vem de `api/conteudo.json`.

### `api/conteudo.json`
Um objeto com chaves por seção: `hero.*` (topo da home), `topo.*` (faixa verde no alto), `menu.*`, `dest.*` ("Os mais buscados"), `cat.*`, `como.*`, `sobre.*`, `faq.itens`, `cta.*`, `pp.*` (página Produtos), `pd.*` (página de cada produto), `ct.*` (contato/WhatsApp), `rod.*` (rodapé), `seo.*`.
- `xxx.ativo: false` esconde a seção inteira.
- `dep.ativo` (depoimentos) deve continuar `false`: os depoimentos antigos eram de exemplo, não são reais.

### `api/produtos.json`
Uma lista. **A ordem da lista é a ordem no site**: os primeiros aparecem em "Os mais buscados".
Campos de cada curso:
```json
{
  "id": "c001",                 // único
  "slug": "nome-do-curso",      // único, sem acento; vira o endereço produto.html?p=nome-do-curso
  "ativo": true,                // false esconde o curso
  "titulo": "Nome do curso",
  "subtitulo": "Descrição completa",
  "descricaoCurta": "Resumo de até ~120 caracteres (aparece no card)",
  "preco": 29.0,                // número, com ponto
  "precoDe": null,              // preço "de" riscado, ou null
  "categoria": "saude",         // renda | negocios | educacao | saude | pessoal
  "tipo": "curso",              // curso | ebook | guia
  "capa": "assets/img/cursos/arquivo.jpg",   // ou URL https://
  "linkHotmart": "https://pay.cakto.com.br/xxxx",  // link de COMPRA (o nome é antigo, é o checkout da Cakto)
  "destaque": true,
  "badge": "mais buscados",     // tarja na capa, ou null
  "nivel": "Todos os níveis", "aulas": null, "horas": null, "paginas": null,
  "beneficios": [...], "paraQuem": [...], "modulos": []
}
```
Os comentários `//` acima são só explicação: no arquivo de verdade o JSON não aceita comentários.
Copie um curso existente como modelo e mude só o necessário.

## Regras do negócio (não quebrar)
1. Todos os cursos custam **menos de R$ 100**.
2. Os 3 cursos próprios ficam **no topo** com a tarja `"mais buscados"`: Sempre Aberta (R$ 49,90), Receita de Chocotone (R$ 19,90), Segurança Infantil em Casa (R$ 29,00). Eles são vendidos e entregues pela **Cakto** (área de membros). Os demais são afiliados da Cakto (links com `?affiliate=`).
3. Os pagamentos são pela **Cakto**. Não escrever "Hotmart" em lugar nenhum visível.
4. Manter a doação ao **GRAACC** (Hospital Infantil do Câncer) e os botões de **Telemedicina** e **Televeterinária**.
5. Não prometer o que não dá para garantir ("acesso vitalício", "ganhe X reais", depoimentos inventados).
6. **Não apagar nem mexer** em `CNAME` e `.nojekyll`: sem eles o domínio sai do ar.

## Como testar antes de publicar
Na pasta do repositório:
```
python -m http.server 8000
```
e abra http://localhost:8000. Confira a home, a página Produtos e um curso, no computador e no celular (largura 375 px).
Depois de editar um JSON, valide: `python -c "import json;json.load(open('api/produtos.json',encoding='utf-8'));json.load(open('api/conteudo.json',encoding='utf-8'));print('ok')"`.

## Como publicar
- Codex na web (chatgpt.com/codex): ao terminar, clique em **Criar PR**, abra o PR no GitHub e clique em **Merge pull request** → **Confirm merge**.
- Codex no computador: faça commit na `main` e `git push`.
Em cerca de 1 minuto o site atualiza. Se o navegador mostrar a versão antiga, recarregue com Ctrl+F5.
Se algo quebrar, no GitHub dá para desfazer: abra o PR que foi juntado e clique em **Revert**.

## O que NÃO é deste repositório
- As aulas dos cursos próprios ficam na **área de membros da Cakto** (conta compraquerendeadm), não aqui.
- O domínio está no Registro.br e o DNS aponta para o GitHub Pages. Não precisa mexer.
