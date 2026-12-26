# Manuais de certificado digital e assinatura digital

Página HTML de documentação pessoal, em português (Brasil), sobre criação, configuração, uso em múltiplos computadores e substituição de certificados autoassinados para assinatura de código com **Inno Setup** e **SignTool** no Windows 11.

> **Importante:** esta página é um manual informativo. Ela não cria certificados nem assina arquivos automaticamente. Os comandos apresentados devem ser executados pelo usuário no ambiente apropriado.

## Arquivos

- `index 25 formatado.html`: versão do HTML com código-fonte organizado para facilitar leitura e manutenção.
- `index 25.html`: versão original, se mantida junto ao projeto.

## Como abrir

1. Baixe ou copie `index 25 formatado.html` para uma pasta local.
2. Abra o arquivo em um navegador moderno (por exemplo, com duplo clique).
3. Use os botões na lateral, ou acima do conteúdo em telas pequenas, para alternar entre os três guias.

A interface funciona **offline** e não depende de servidor, instalação de pacotes ou conexão à internet. Os links de referência externos, porém, exigem acesso à internet para serem consultados.

## Conteúdo dos três guias

1. **Criação e configuração da assinatura digital:** instalação do Windows SDK Signing Tools, localização do SignTool, criação de certificado autoassinado, assinatura de teste, confiança local, integração com Inno Setup, backup e diagnóstico.
2. **Configuração de outros computadores:** preparação e importação protegida do PFX, instalação das ferramentas, configuração e validação nos notebooks adicionais, checklist e cuidados de segurança.
3. **Renovação do certificado:** criação de um certificado substituto, backup, atualização do Thumbprint no SignTool, testes e atualização dos demais notebooks.

Os procedimentos usam nomes, datas e caminhos de exemplo específicos do ambiente documentado. **Não copie caminhos, Thumbprints ou nomes de certificado sem conferir os valores reais do seu computador.**

## Estrutura do código

O projeto é um único arquivo HTML com três partes principais:

- **HTML:** cabeçalho, aviso de escopo, conteúdo dos três manuais, navegação e rodapé.
- **CSS interno (`<style>`):** cores, tipografia, cartões, blocos de código, tabelas, modo escuro e adaptação a telas menores.
- **JavaScript interno (`<script>`):** alternância entre os artigos `#manual1`, `#manual2` e `#manual3` por meio dos botões com `data-target`.

A navegação usa o atributo `hidden` para ocultar os manuais inativos e atualiza `aria-current` nos botões. Não há bibliotecas externas.

## Personalização e manutenção

- **Textos:** edite o conteúdo dentro de cada `<article id="manual1">`, `<article id="manual2">` ou `<article id="manual3">`.
- **Aparência:** ajuste as variáveis CSS declaradas em `:root` e as regras dentro de `<style>`.
- **Navegação:** mantenha os valores de `data-target` iguais aos IDs dos artigos correspondentes.
- **Novos guias:** crie um novo artigo e um botão correspondente; atualize também os indicadores de quantidade dos guias, se necessário.
- **Comandos e referências:** revise periodicamente as versões do SDK, os caminhos de instalação, os links oficiais e as orientações de segurança.

Após qualquer alteração, abra o HTML no navegador e confira os três botões, a legibilidade em celular, o modo claro/escuro, as tabelas e os blocos de comandos.

## Segurança

- Certificados **autoassinados** são apropriados para cenários locais e de teste, mas não fornecem reputação pública nem garantem ausência de avisos do SmartScreen.
- Arquivos **PFX contêm ou podem conter chave privada**. Proteja-os com senha forte, armazenamento seguro e acesso restrito; não os publique no repositório.
- Só importe certificados para autoridades raiz confiáveis após verificar sua origem e impressão digital. Isso altera a confiança do sistema ou usuário.
- Distribua a chave privada apenas a computadores que realmente precisem assinar arquivos. Para simples verificação, não é necessário compartilhar o PFX.
- Confira a validade do certificado e avalie o uso de carimbo de data/hora quando aplicável.

## Tecnologias

- HTML5
- CSS3, com layout responsivo e preferência de tema do sistema
- JavaScript puro (sem dependências)

## Referências

- [Windows SDK](https://learn.microsoft.com/pt-br/windows/apps/windows-sdk/downloads)
- [Microsoft SignTool](https://learn.microsoft.com/pt-br/windows/win32/seccrypto/using-signtool-to-sign-a-file)
- [PowerShell New-SelfSignedCertificate](https://learn.microsoft.com/pt-br/powershell/module/pki/new-selfsignedcertificate)
- [Inno Setup: SignTool](https://jrsoftware.org/inno-setup/documentation/topic_setup_signtool.htm)

## Observação

Este README descreve o funcionamento da página e resume seu conteúdo. Para executar os procedimentos, consulte as instruções completas e os avisos presentes em cada guia do HTML.
