# Prescrição de agonistas de GLP-1

Ferramenta em uma página (HTML, CSS e JavaScript, sem servidor) para prescrever agonistas de GLP-1/GIP: esquema de titulação, cliques, custo por rede de farmácia e por programa de laboratório, receita de controle especial e orientações ao paciente.

## Arquivos

- `index.html`: a página. Funciona sozinha: traz uma cópia dos preços e dos estudos de 06/12/2026.
- `precos.json`: preços, programas dos laboratórios e mudanças da última checagem. Se estiver ao lado do `index.html`, a página usa este arquivo no lugar da cópia embutida.
- `estudos.json`: última checagem de estudos científicos, mostrada no rodapé. Mesma regra.

## Publicar no GitHub Pages

1. Crie um repositório e envie os três arquivos para a raiz.
2. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. O endereço fica `https://<seu-usuário>.github.io/<repositório>/`.

Para atualizar preços ou estudos, substitua só `precos.json` ou `estudos.json`.

## Avisos

- Ferramenta de apoio; não substitui a bula vigente nem o julgamento clínico. Doses por cliques são uso fora da bula.
- A senha do modo médico só esconde a tela. Num repositório público, qualquer pessoa pode ler o código e os dados da página.
