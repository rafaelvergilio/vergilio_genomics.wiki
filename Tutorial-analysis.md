
# Filtragem GBS
# Edição das sequências
## Remoção de indivíduos com o vcftools
- O *vcftools* é capaz de remover indivíduos a partir de um arquivo vcf.
```
vcftools --vcf seqT_allth_105sam_ldout.vcf --remove INDVtoREM.txt --recode --out seqT_allth_ldout_96sam
```


> [!NOTE] Exemplo de arquivo com as amostras para serem removidas
> jt01
ch02
st02
st04
sr03
sr01
dg01
si04
mn02

## Converter .vcf para .phy
Para a montagem da árvore filogenética com o *raxml-ng*, é necessário converter o arquivo .vcf para .phy. Para isso, utilizei o **PGDspider**.
![[Pasted image 20231018162740.png]]
![[Pasted image 20231018162911.png]]
![[Pasted image 20231018162922.png]]
![[Pasted image 20231018163119.png]]

# Desequilíbrio de ligação
# Isolamento por distância
# Isolamento por ambiente
# Árvore filogenética
A árvore filogenética foi feita com o raxml
## 85th
### Check
```
raxml-ng --check --msa /home/rafaelv/vergilio/raxml/seqT_85th_ldout_96sam.phy --model GTR+G --prefix /home/rafaelv/vergilio/raxml/N1 --threads 1 --seed 2
```
### Parse
```
raxml-ng --parse --msa /home/rafaelv/vergilio/raxml/seqT_85th_ldout_96sam.phy --model GTR+FO+G4m --prefix /home/rafaelv/vergilio/raxml/N2 --threads 1 --seed 2
```
### tree
```
raxml-ng  --msa /home/rafaelv/vergilio/raxml/N2.raxml.rba --prefix //home/rafaelv/vergilio/raxml/N3 --threads 32 --seed 12
```

# STRUCTURE
# sNMF
# PCA
# ENMs
# Índices de diversidade e diferenciação genética
## FST
O FST foi calculado de duas maneiras distintas. Primeiro, através do software *vcftools* e posteriormente através do software *Arlequin*.
### FST com o vcftools
#### Inputs
1. Arquivos de texto com uma lista de amostras daquela população (um arquivo por população)
> [!Note] Exemplo de Input de população para vcftools
> ia05
ia04
ia03
tu03
an02
ib04
ib01
ib03
ib02
jr13
jr01
ng04
ng03
ng05
ua02
ua06
cn05
cn02
st04
st02
ch02
2. Arquivo **.vcf**

Rodei uma análise para cada par de populações para calcular o FST para a par entre populações.
```
vcftools --vcf seqT_allth_102sam.vcf --weir-fst-pop WS_ecol.txt --weir-fst-pop SF_ecol.txt --out fst_seqT_allth_ldout_102sam_WSxSF
```

Após rodar todos os pares de dados, é possível gerar um arquivo agrupando todos os arquivos gerados
```
cat fst_seqT_allth_ldout_102sam_* > all_fst_allth_ldout_94sam_8ecol.txt
```

# Inferência Demográfica
## Gerando arquivos SFS
Gerei arquivos SFS a partir do arquivo VCF utilizando o programa *easySFS*
### Preview
Verificar o padrão de distribuição do SFS
```
`./easySFS.py -i input.vcf -p pops_file.txt --preview`
```
### Rodando easySFS
```
./easySFS.py -i seqT_allth_94sam_ldout.vcf -p popmap_94sam_8ecolname.txt --proj 48,38,24,18,22,12,12,14 -a -f --prefix seqT_8ecol
```
Os resultados gerados são uma sequência de arquivos calculando os valores de SFS para cada população e entre as populações

![[Tutorial completo do paper de filogeografia_image_1.png]]
Importante ressaltar que o fastsimcoal entende as populações como números de 0 a n. Dessa maneira, é importante ter uma lista separada de qual população corresponde a cada número.
Interessante mover esses arquivos para a pasta onde será realizado as análises demográficas.
## fastsimcoal

### Procedimento para listar bestlikelihood
```
cat run{1..100}/seqT_8ecol/seqT_8ecol.bestlhoods | grep -v MaxObsLhood | awk '{print NR,$1,$2,$3,$4,$5,$6,$7,$8,$9,$10,$11}' | sort -k 11
