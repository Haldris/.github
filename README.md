# Guia de marca | Haldris

**Bibliotecas e ferramentas para quem desenvolve em .NET.**

[Guia visual](https://haldris.github.io/.github/) · [PDF](https://raw.githubusercontent.com/Haldris/.github/main/docs/haldris-guia-de-marca.pdf) · [Kit completo (.zip)](https://raw.githubusercontent.com/Haldris/.github/main/docs/haldris-identidade-visual-v1.0.zip) · [Arquivos](docs/assets/)

![Haldris — Software Engineering](docs/assets/haldris-horizontal-claro.svg)

## 1. Posicionamento

A Haldris cria bibliotecas e ferramentas para o ecossistema .NET, com APIs explícitas, exemplos reproduzíveis e uma atenção especial à compatibilidade. Os componentes devem resolver um problema definido sem exigir que a equipe troque sua arquitetura.

**Público:** Desenvolvedores .NET, mantenedores de bibliotecas e equipes que precisam avaliar, integrar e atualizar dependências.

**Princípio:** Deixar claro o que uma ferramenta faz, o que requer e como se comporta quando algo falha.

- **APIs explícitas:** Documente entradas, saídas, cancelamento e como o consumidor recebe erros.
- **Compatibilidade:** Informe a matriz de versões testadas, mudanças incompatíveis e o caminho de migração.
- **Integração verificável:** Dê um exemplo mínimo completo, com pré-requisitos e resultado esperado.

Escreva Haldris em texto corrido. A caixa alta pertence à arte. Software Engineering é o descritor institucional, não um slogan. Em textos explicativos em português, use “engenharia de software”. Para bios em inglês: *Libraries and tools for .NET developers.*

## 2. Logotipo

O monograma H usa formas conectadas para sugerir uma ponte. Preserve os vãos internos, que ajudam a distinguir o H em tamanhos reduzidos.

- **Horizontal:** Padrão para cabeçalhos, sites e materiais com espaço lateral. [SVG](docs/assets/haldris-horizontal-claro.svg)
- **Vertical:** Use em capas, peças quadradas e composições centralizadas. [SVG](docs/assets/haldris-vertical-claro.svg)
- **Compacta:** Sem o descritor. Use quando “Software Engineering” ficaria ilegível. [SVG](docs/assets/haldris-assinatura-compacta-claro.svg)
- **Símbolo:** Use sozinho em avatar, favicon ou app já identificado pelo nome. [SVG](docs/assets/haldris-icone-claro.svg)
- **Cor para fundo escuro:** Mantém as cores do símbolo e clareia os textos. Se faltar contraste, use a versão branca. [SVG](docs/assets/haldris-horizontal-escuro.svg)
- **Monocromática branca:** Para fundo escuro ou fotos com área uniforme e contraste suficiente. [SVG](docs/assets/haldris-horizontal-mono-negativo.svg)

**Área de proteção.** Reserve em todos os lados pelo menos ¼ da altura visível do símbolo. Meça a forma, não o limite transparente do arquivo. Ao usar outra marca na mesma peça, respeite o maior respiro dos dois guias.

**Tamanhos mínimos.** Em tela, use o logotipo horizontal a partir de 200 px de largura e o vertical a partir de 180 px. Abaixo disso, use a compacta (mínimo 120 px) ou apenas o símbolo. Em papel, comece por 50 mm (horizontal), 45 mm (vertical) ou 8 mm (símbolo) e valide com uma prova. Em 16 px, teste o favicon monocromático na aba do navegador.

**Usos incorretos:**

- Não estique, incline, redesenhe ou altere as cores.
- Não aplique sombras, contornos ou brilhos.
- Mantenha textos, ornamentos e outros logos fora da área de proteção.
- Em fotos movimentadas, use um fundo uniforme atrás do logo.

## 3. Sistema visual

| Cor | HEX | RGB | Uso |
| --- | --- | --- | --- |
| Verde | #008751 | 0, 135, 81 | Cor do símbolo e acentos |
| Azul | #005DA4 | 0, 93, 164 | Cor do símbolo; links no fundo branco |
| Amarelo | #F9A825 | 249, 168, 37 | Destaques pontuais, com texto escuro |
| Verde-claro | #4CAF50 | 76, 175, 80 | Cor do símbolo e grafismos, não para texto sobre branco |
| Grafite | #1A222D | 26, 34, 45 | Nome da marca e texto principal |
| Cinza | #707985 | 112, 121, 133 | Assinatura; para texto corrido use grafite |

**Pares de interface.** Grafite #1A222D sobre branco (16.02:1); ação #00623F sobre branco (7.45:1); branco sobre fundo institucional #12271F (15.72:1). No amarelo, use texto escuro.

**Tipografia.** Use a fonte do sistema (Segoe UI no Windows) para interfaces e materiais de trabalho. Use ui-monospace ou Consolas em código. Títulos: peso 700–750 e entrelinha 1,1; corpo: peso 400 e entrelinha 1,5 a 1,65. Parta de 16 px para texto e 14 px para notas. Não reconstrua a assinatura com fontes.

**Composição.** Use uma base neutra e um destaque de cor por bloco. Em fotografias, prefira cenas relacionadas ao assunto, com luz natural e composição simples. Não use imagens genéricas para sugerir clientes ou produtos inexistentes. Em interfaces, use uma unidade de espaçamento de 8 px.

**Movimento.** Se houver animação, revele o símbolo uma vez (até 600 ms) e termine com o logotipo intacto. Ofereça versão estática e respeite a preferência por movimento reduzido.

## 4. Voz e mensagem

Técnica, precisa e sem rodeios. Use os nomes da API e os termos de plataforma como aparecem no código. Diferencie recurso planejado, experimental e disponível.

- **Prefira:** “A opção é desativada por padrão. Ative-a se a aplicação precisar processar registros em segundo plano.”
- **Evite:** “A biblioteca mais robusta e universal para qualquer aplicação .NET.”

**Bio curta:** Bibliotecas e ferramentas para .NET, com APIs explícitas, atenção à compatibilidade e exemplos que você pode reproduzir.

## 5. Aplicações

No README, use o nome do projeto no título e a assinatura da Haldris como autoria. Para o ícone de um pacote, use o PNG quadrado de 128 px. Em uma nota de versão, priorize a mudança, o impacto e o passo de migração, nessa ordem.

Para novos pacotes, designe um nome consistente com o repositório e confirme a disponibilidade antes de publicar. A presença do logotipo não implica reserva de prefixo, selo de verificação ou suporte de terceiros.

**Coassinatura.** Mantenha arquivos independentes. Alinhe as marcas pelo centro óptico, dê peso visual equivalente e separe com espaço ou divisor. Não use expressões como “parceiro oficial” ou selos sem autorização.

**Checklist de publicação:**

- Confira nome, fundo, respiro e tamanho na peça final.
- Use texto alternativo quando a imagem identificar a marca. Deixe-o vazio se o nome já estiver junto da imagem.
- Em interfaces, procure 4,5:1 para texto normal e 3:1 para texto grande. Não use só a cor para comunicar estados.
- Para impressão, envie o PDF vetorial e faça uma prova. A paleta é sRGB, sem equivalência CMYK ou Pantone homologada.

## 6. Downloads

SVG para web e edição vetorial, PNG transparente para documentos e PDF vetorial para impressão.

| Arquivo | Formatos e tamanhos |
| --- | --- |
| Horizontal · Fundo claro | [SVG](docs/assets/haldris-horizontal-claro.svg) · [PNG](docs/assets/haldris-horizontal-claro.png) · [PDF](docs/assets/haldris-horizontal-claro.pdf) |
| Horizontal · Fundo escuro | [SVG](docs/assets/haldris-horizontal-escuro.svg) · [PNG](docs/assets/haldris-horizontal-escuro.png) |
| Horizontal · Monocromático positivo | [SVG](docs/assets/haldris-horizontal-mono-positivo.svg) · [PNG](docs/assets/haldris-horizontal-mono-positivo.png) · [PDF](docs/assets/haldris-horizontal-mono-positivo.pdf) |
| Horizontal · Monocromático negativo | [SVG](docs/assets/haldris-horizontal-mono-negativo.svg) · [PNG](docs/assets/haldris-horizontal-mono-negativo.png) · [PDF](docs/assets/haldris-horizontal-mono-negativo.pdf) |
| Vertical · Fundo claro | [SVG](docs/assets/haldris-vertical-claro.svg) · [PNG](docs/assets/haldris-vertical-claro.png) · [PDF](docs/assets/haldris-vertical-claro.pdf) |
| Vertical · Fundo escuro | [SVG](docs/assets/haldris-vertical-escuro.svg) · [PNG](docs/assets/haldris-vertical-escuro.png) |
| Vertical · Monocromático positivo | [SVG](docs/assets/haldris-vertical-mono-positivo.svg) · [PNG](docs/assets/haldris-vertical-mono-positivo.png) · [PDF](docs/assets/haldris-vertical-mono-positivo.pdf) |
| Vertical · Monocromático negativo | [SVG](docs/assets/haldris-vertical-mono-negativo.svg) · [PNG](docs/assets/haldris-vertical-mono-negativo.png) · [PDF](docs/assets/haldris-vertical-mono-negativo.pdf) |
| Compacta, sem descritor · Fundo claro | [SVG](docs/assets/haldris-assinatura-compacta-claro.svg) · [PNG](docs/assets/haldris-assinatura-compacta-claro.png) |
| Compacta, sem descritor · Fundo escuro | [SVG](docs/assets/haldris-assinatura-compacta-escuro.svg) |
| Compacta, sem descritor · Monocromático positivo | [SVG](docs/assets/haldris-assinatura-compacta-mono-positivo.svg) · [PNG](docs/assets/haldris-assinatura-compacta-mono-positivo.png) |
| Compacta, sem descritor · Monocromático negativo | [SVG](docs/assets/haldris-assinatura-compacta-mono-negativo.svg) |
| Símbolo isolado · Fundo claro | [SVG](docs/assets/haldris-icone-claro.svg) · [PNG](docs/assets/haldris-icone-claro.png) |
| Símbolo isolado · Fundo escuro | [SVG](docs/assets/haldris-icone-escuro.svg) · [PNG](docs/assets/haldris-icone-escuro.png) |
| Símbolo isolado · Monocromático positivo | [SVG](docs/assets/haldris-icone-mono-positivo.svg) · [PNG](docs/assets/haldris-icone-mono-positivo.png) |
| Símbolo isolado · Monocromático negativo | [SVG](docs/assets/haldris-icone-mono-negativo.svg) · [PNG](docs/assets/haldris-icone-mono-negativo.png) |
| Ícone PNG · Cor | [16 px](docs/assets/haldris-icone-claro-16.png) · [32 px](docs/assets/haldris-icone-claro-32.png) · [48 px](docs/assets/haldris-icone-claro-48.png) · [64 px](docs/assets/haldris-icone-claro-64.png) · [128 px](docs/assets/haldris-icone-claro-128.png) · [256 px](docs/assets/haldris-icone-claro-256.png) |
| Ícone PNG · Escuro | [16 px](docs/assets/haldris-icone-mono-positivo-16.png) · [32 px](docs/assets/haldris-icone-mono-positivo-32.png) · [48 px](docs/assets/haldris-icone-mono-positivo-48.png) · [64 px](docs/assets/haldris-icone-mono-positivo-64.png) · [128 px](docs/assets/haldris-icone-mono-positivo-128.png) · [256 px](docs/assets/haldris-icone-mono-positivo-256.png) |
| Ícone PNG · Branco | [16 px](docs/assets/haldris-icone-mono-negativo-16.png) · [32 px](docs/assets/haldris-icone-mono-negativo-32.png) · [48 px](docs/assets/haldris-icone-mono-negativo-48.png) · [64 px](docs/assets/haldris-icone-mono-negativo-64.png) · [128 px](docs/assets/haldris-icone-mono-negativo-128.png) · [256 px](docs/assets/haldris-icone-mono-negativo-256.png) |
| Favicon e atalhos | [ICO](docs/assets/favicon.ico) · [Apple Touch PNG](docs/assets/apple-touch-icon.png) |
| Implementação | [CSS](docs/assets/tokens.css) · [JSON](docs/assets/tokens.json) |

Ao usar os arquivos para identificar a marca, preserve a arte e não sugira endosso, parceria ou representação. Para usos promocionais e alterações, valide com o responsável pela marca. A publicação do kit não concede licença sobre o logotipo nem altera a licença de repositórios de software.

**Versão 1.0 · 9 de dezembro de 2026.**
