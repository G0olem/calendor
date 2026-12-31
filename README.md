# Arquivo Calendor — site de revelações

Site estático em HTML, CSS e JavaScript, pronto para publicar no GitHub Pages.

## Publicar no GitHub

1. Entre no GitHub e crie um repositório chamado `arquivo-calendor`.
2. Marque o repositório como **Public** (o GitHub Pages gratuito funciona com repositórios públicos).
3. Extraia os arquivos deste ZIP.
4. Envie `index.html` e este `README.md` para a página principal do repositório (**Add file → Upload files → Commit changes**).
5. Abra **Settings → Pages**.
6. Em **Build and deployment**, selecione **Deploy from a branch**.
7. Em **Branch**, escolha `main` e `/ (root)`, depois clique em **Save**.
8. Aguarde a publicação. O endereço será parecido com `https://SEU-USUARIO.github.io/arquivo-calendor/`.

## Configurar a primeira revelação

Abra `index.html` e procure no final por:

```js
const DATA_PRIMEIRA_REVELACAO = "2027-01-01T20:00:00-03:00";
```

Troque pela data e horário em que deseja liberar o primeiro registro. O site libera automaticamente um novo registro a cada cinco dias.

## Editar as revelações

No mesmo arquivo, procure `const REVELACOES = [`.

Cada item tem:
- `titulo`: título exibido no cartão e no documento.
- `resumo`: pequena chamada na página.
- `corpo`: conteúdo do documento. Pode usar HTML simples, como `<p>...</p>` e `<strong>...</strong>`.
- `codigo`: código do arquivo.

Os itens 2 a 12 são espaços de exemplo. Substitua os textos entre colchetes pelas revelações reais. Não altere a ordem se quiser manter a sequência automática.

## Observação importante

O desbloqueio usa a data e o relógio do navegador de quem visita. É ótimo para uma página de divulgação simples, mas não é um bloqueio seguro contra quem inspeciona o código-fonte. Como o conteúdo fica no próprio `index.html`, alguém tecnicamente experiente pode encontrá-lo antes da data. Para segredos que precisam ficar realmente privados, seria necessário um serviço com backend.
