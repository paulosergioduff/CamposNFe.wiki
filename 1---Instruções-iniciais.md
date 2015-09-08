###  Primeiro passo
Após baixar a versão escolhida no site, descompacte a pasta.

### Segundo passo
Copie os arquivos para a pasta do seu servidor PHP de sua escolha. Certifique-se de dar as devidas permissões de pastas.

### Terceiro passo
Inclua o arquivo "main.php" na sua aplicação.

### Quarto passo
Para ter acesso direto a um campo, segue a sintaxe:

`<?php 
include "class/tipodecampo.class.php";
 $tipodecampo = new  TipoDeCampoNFe;
 echo $tipodecampo->campo; ?>`


Na prática:

`
<?php
include "class/totais.class.php";
$totais = new  CamposTotaisNFe;
echo $totais->totalinicio = "<total>"; // Inicia campo referente aos totais
?>`

### OBS:

Até o final da edição desta Wiki, o arquivo "main.php" não possui o textarea fechado no html. Será corrigido  na próxima atualização. É recomendado que o textarea seja mantido na sua aplicação como forma de encontrar problemas na geração do XML.






