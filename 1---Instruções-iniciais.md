###  Primeiro passo
Após baixar a versão escolhida no site, certifique-se de dar as devidas permissões de pastas.

### Segundo passo
Copie os arquivos para a pasta do seu servidor PHP.

### Terceiro passo
Inclua o arquivo "main.php" na sua aplicação.

### Quarto passo
Para ter acesso direto a um campo, segue a sintaxe:

`<?php include 
"class/tipodecampo.class.php";
 $tipodecampo = new  TipoDeCampoNFe;
 echo $tipodecampo->campo; ?>`


Na prática:

`
<?php
include "class/totais.class.php";
$totais = new  CamposTotaisNFe;
echo $totais->totalinicio = "<total>"; // Inicia campo referente aos totais
?>`






