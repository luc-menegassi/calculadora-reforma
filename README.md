# Preço 2026 x 2027 (Reforma Tributária)

Planilha web que calcula o NET a partir do preço de 2026 e forma o preço de 2027.
HTML, CSS e JavaScript puros, em um único arquivo. Os dados ficam só no navegador.

## Publicar no GitHub Pages
1. Crie um repositório (ex.: `calculadora-reforma`). No plano gratuito ele precisa ser público.
2. Use **Add file > Upload files** e envie `index.html` e `README.md`.
3. Vá em **Settings > Pages**. Em **Source**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Aguarde alguns minutos. O endereço será `https://SEU-USUARIO.github.io/calculadora-reforma/`.

## Fórmulas
2026:
- ICMS = preço × ICMS%
- PIS/Cofins = (preço − ICMS) × PIS/Cofins%
- NET = preço − ICMS − PIS/Cofins

2027:
- CBS = NET × CBS%
- IBS = NET × IBS%
- CBS/IBS na base do ICMS: preço = (NET + CBS + IBS) ÷ (1 − ICMS%)
- Fora da base: preço = NET ÷ (1 − ICMS%) + CBS + IBS

Com a opção "Tirar o ICMS da base do PIS/Cofins" desmarcada, o PIS/Cofins incide sobre o preço cheio.

## Padrões
CBS 10,4% e IBS 0,1% (2027). Confira a legislação vigente antes de usar.

## Limites
Não considera IPI, Imposto Seletivo, substituição tributária, Simples Nacional, benefícios fiscais nem créditos.
