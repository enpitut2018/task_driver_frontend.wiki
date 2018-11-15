# Atomic Designについて
コンポーネントを分割する際の指針となる考え方。ページを構成する要素をatoms, molecules, organisms, templates, pagesという段階に分けて考える。
## atoms
ボタンやフォントなど最小の構成要素。
## molecules
複数のatomを組み合わせて作られる構成要素。
## organisms
複数のmoleculeを組み合わせて作られる構成要素。
## templates
複数のorganismを組み合わせて作られるページの枠組み。nuxt.jsではlayoutに相当。
## pages
テンプレートから実際に描画される具体的なページ。nuxt.jsではpagesに相当。