# TOQUE E SEDA — Distribuição de releases

## Finalidade
Este repositório público será usado somente para distribuir pacotes assinados de atualização do Gerenciador. O código-fonte permanece no repositório privado.

## Estado atual
**Preparação; nenhum pacote de atualização foi publicado.** Não use este repositório como canal de atualização até que:
1. a verificação Ed25519 esteja integrada à interface e ao bootstrap estável;
2. a chave pública oficial seja provisionada ao Gerenciador por um canal confiável e separado;
3. a aplicação, a recuperação e a inicialização sejam homologadas em uma cópia isolada do Windows.

Um hash SHA-256 confere integridade, mas não comprova quem publicou o pacote. A instalação exige assinatura válida com uma chave previamente confiável.

## Formato planejado
Cada release aprovado deverá fornecer:
- `manifest.json`: metadados e hashes dos arquivos;
- `manifest.sig`: assinatura Ed25519 do manifesto;
- `package.zip`: arquivos permitidos do Gerenciador.

O chaveiro confiável será provisionado separadamente. Não obtenha a chave de confiança deste repositório.

## Não publicar aqui
Código-fonte, banco de dados, dados de vendas ou estoque, backups, credenciais, chaves privadas, nem pacotes temporários ou sem assinatura válida.
