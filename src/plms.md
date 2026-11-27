# Protein Language Models


## Protein language models based on sequence

|model|year|architecture|type|comment|
|--|--|--|--|--|
|ProtBERT|2020|BERT|proteins|global attention layers|
|ESM-1|2020|BERT|proteins|protein_bert_base|
|ESM-1b|2020|ROBERTA|proteins|roberta_large|
|ESM-1v|2021|ROBERTA|proteins|roberta_large - trained on uniref90|
|ESM2|2022|-|proteins||

## Protein language models based on sequence and structure
a
|model|year|architecture|type|
|--|--|--|--|
|SaNano|2026|SaProt|VHH||
|SaProt|2026|SaProt|proteins||

### Inverse Folding models

|modele|année|architecture|comment|
|--|--|--|--|
|ESM-IF|2022|esm||
|ANTIFOLD|2024|esm|fine tuned version of esm-if|

## Tokenisers

|modele|tokens|details|comment|
|--|--|--|--|
|ProtBERT|20 aa + U (selenocystein) + X (unknown) + extra tokens|ACDEFGHIKLMNPQRSTVWY + U + X '\<OTHER>', '\<START>', '\<END>', '\<PAD>'|sequence has a start and end token, other is when completely unknown|
|esm-1|20 aa + XBUZO (nonstandard or unk), dot for gaps?|LAGVSERTIDPKQNFYMHWCXBUZO\.\- "\<null_0>", "\<pad>", "\<eos>", "\<unk>","\<cls>", "\<mask>", "\<sep>"||
|esm-1b|20 aa + XBUZO (nonstandard or unk), dot for gaps?|LAGVSERTIDPKQNFYMHWCXBUZO\.\- "\<pad>", "\<eos>", "\<unk>","\<cls>", "\<mask>"||
|esm-1v|20 aa + XBUZO (nonstandard or unk), dot for gaps?|LAGVSERTIDPKQNFYMHWCXBUZO\.\- "\<pad>", "\<eos>", "\<unk>","\<cls>", "\<mask>"||
|ESM2|33 tokens, same alphabet as esm-1b. 20 canonical amino acids, plus `X` (unknown), `B` (Asx), `Z` (Glx), `U` (selenocysteine), `O` (pyrrolysine), `.`/`-` for gaps; anything else falls back to `<unk>`.|LAGVSERTIDPKQNFYMHWCXBUZO\.\- + "\<cls>", "\<pad>", "\<eos>", "\<unk>", "\<null_1>", "\<mask>"|The vocabulary has **33 tokens**, identical to ESM-1b — the model names encode it: `esm2_t33_650M_UR50D` = 33 tokens, 650M parameters,  UniRef50.|
