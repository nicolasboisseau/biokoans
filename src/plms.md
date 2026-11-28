# Open sourced Protein Language Models

This page is a compact review of the main protein language models issued in open source.
Folding models are not covered in this page.


## Protein language models based on sequence

|model|year|architecture|type|comment|
|--|--|--|--|--|
|ProtBERT|2020|BERT|proteins|global attention layers|
|ESM-1|2020|BERT|proteins|protein_bert_base|
|ESM-1b|2020|ROBERTA|proteins|roberta_large|
|ESM-1v|2021|ROBERTA|proteins|roberta_large - trained on uniref90|
|ProtT5|2021|T5 encoder-decoder (XL = T5-3B, XXL = T5-11B), encoder used for embeddings|proteins|ProtTrans; pretrained on BFD100 then refined on UniRef50 (45M seqs), seq len 512, span-corruption objective (15% of residues masked); open weights on HF: Rostlab/prot_t5_xl_uniref50, Rostlab/prot_t5_xxl_uniref50|
|ESM2|2022|encoder-only transformer, BERT-style MLM + RoPE positional embeddings|proteins|6 scales 8M-15B on UniRef50 (650M = 33 layers x 1280 dim, 15B = 48 x 5120); 3B is the ESMFold backbone|
|ESM-C|2024|encoder-only transformer, Pre-LN + RoPE + SwiGLU, no biases|proteins|300M/600M/6B, MIT weights; 6.2T tokens from UniRef+MGnify+JGI (70% identity clusters), context 512 then 2048; 300M ~ ESM2-650M perf; representation model, generation is ESM3|
|AbLang-1|2022|RoBERTa-style encoder (AbHead, hidden 768), MLM|antibodies|heavy model on 14.1M OAS heavy seqs, light on 187K light seqs; MLM: 1-25% of residues selected, 80/10/10; restores missing residues (*) better than IMGT germlines and ESM-1b, 7x faster|
|AbLang-2|2024|encoder-only transformer, 12 layers x 480 hidden (20 heads), SwiGLU + RoPE|antibodies|OAS 35.6M unpaired + 1.26M paired; unpaired and paired checkpoints (ablang2-paired); reduces germline bias for residue prediction and design|
|AntiBERTy|2021|BERT, 8 layers x 512 hidden (8 heads), 26M params, MLM + classification heads (species, chain type, CDR grafting)|antibodies|558M antibody variable-domain seqs from OAS; MIT code + weights (HF jeffruffolo/AntiBERTy, arXiv 2112.07782); embeddings used by IgFold|

To add: IgBert, IgT5, IgLM, nanoBERT

## Protein language models based on sequence and structure

|model|year|architecture|type|comment|
|--|--|--|--|--|
|SaProt|2023|SaProt|proteins|structure-aware vocabulary combining residues with Foldseek 3Di states|
|SaNano|2026|SaProt|VHH|fine-tuned from SaProt-650M on VHH sequences, using sequence plus predicted structure.|
|ESM3|2024|multimodal generative transformer (sequence+structure+function token tracks)|proteins|1.4B open (`esm3_sm_open_v1`), also 7B and 98B; generative masked LM with iterative sampling over all tracks; 98B trained on 2.78B proteins / 771B tokens; generated esmGFP|

To add: ProstT5, ProSST

### Inverse Folding models

|model|year|architecture|comment|
|--|--|--|--|
|ESM-IF|2022|esm||
|ANTIFOLD|2024|esm|fine tuned version of esm-if|

To add: ProteinMPNN, LigandMPNN

## Tokenisers

|model|tokens|details|comment|
|--|--|--|--|
|ProtBERT|20 aa + U (selenocystein) + X (unknown) + extra tokens|ACDEFGHIKLMNPQRSTVWY + U + X '\<OTHER>', '\<START>', '\<END>', '\<PAD>'|sequence has a start and end token, other is when completely unknown|
|ProtT5|20 aa + X (unknown) + special tokens; rare aa U/Z/O/B mapped to X|ACDEFGHIKLMNPQRSTVWY + X, space-separated ("P R T E I N O") so each residue is one token inside the 32,100-token T5 SentencePiece vocab + "\<pad>"=0, "\</s>"=1, "\<unk>"=2, \<extra_id_0>..\<extra_id_99> sentinels|uppercase only (do_lower_case=False); one token per residue plus trailing \</s>; masking is T5-style span corruption via the \<extra_id_*> sentinels, there is no [MASK] token|
|esm-1|20 aa + XBUZO (nonstandard or unk), dot for gaps?|LAGVSERTIDPKQNFYMHWCXBUZO\.\- "\<null_0>", "\<pad>", "\<eos>", "\<unk>","\<cls>", "\<mask>", "\<sep>"||
|esm-1b|20 aa + XBUZO (nonstandard or unk), dot for gaps?|LAGVSERTIDPKQNFYMHWCXBUZO\.\- "\<pad>", "\<eos>", "\<unk>","\<cls>", "\<mask>" <null_1>||
|esm-1v|20 aa + XBUZO (nonstandard or unk), dot for gaps?|LAGVSERTIDPKQNFYMHWCXBUZO\.\- "\<pad>", "\<eos>", "\<unk>","\<cls>", "\<mask>"||
|ESM2|20 canonical aa, plus `X` (unknown), `B` (Asx), `Z` (Glx), `U` (selenocysteine), `O` (pyrrolysine), `.`/`-` for gaps; anything else falls back to `<unk>`.|LAGVSERTIDPKQNFYMHWCXBUZO\.\- + "\<cls>", "\<pad>", "\<eos>", "\<unk>", "\<null_1>", "\<mask>"|The vocabulary has **33 tokens**, identical to ESM-1b UniRef50.|
|ESM-C|33 tokens, same alphabet as ESM-2|EsmSequenceTokenizer: LAGVSERTIDPKQNFYMHWCXBUZO\.\- + "\<cls>", "\<pad>", "\<eos>", "\<unk>", "\<null_1>", "\<mask>"|one token per residue; context up to 2048 (vs 1024 for ESM-2)|
|ESM3|3 tracks: sequence 33 + structure 4096+5 + function keywords|seq: LAGVSERTIDPKQNFYMHWCXBUZO\.\- + "\<cls>", "\<pad>", "\<eos>", "\<unk>", "\<mask>" (33); struct: VQ-VAE 4096 codes + "\<mask>", "\<eos>", "\<bos>", "\<pad>", "\<chainbreak>"; func: GO/InterPro keywords + "\<lsh:i>" + "\<pad>", "\<motif>", "\<unk>", "\<none>"|generative masked LM over all tracks; per-residue structure codes, multi-hot function annotations|
|AbLang-1|20 aa + X + * + special tokens|ACDEFGHIKLMNPQRSTVWY + X + * (gap/missing residue) + "[PAD]", "[UNK]", "[CLS]", "[SEP]", "[MASK]"|one token per residue, uppercase, space-separated; * marks missing residues to restore|
|AbLang-2|vocab_size 37: 20 aa + X Z B J U O + . * - ? + 7 specials|ACDEFGHIKLMNPQRSTVWY + X Z B J U O + . * - ? + "\<pad>", "\<cls>", "\<eos>", "\<unk>", "\<mask>", "\<null>", "\|" (sep)|one token per residue; paired input = VH + \| + VL; * = missing residue|
|AntiBERTy|25 tokens: 20 aa + 5 specials|"[PAD]"=0, "[UNK]"=1, "[CLS]"=2, "[SEP]"=3, "[MASK]"=4, then ACDEFGHIKLMNPQRSTVWY (ids 5-24)|one token per residue (plain string read char-by-char, no sub-word splitting); wrapped as [CLS] seq [SEP]; right-padded with [PAD] to longest in batch + attention mask; max 512 positions = 510 residues; uppercase only, anything outside the 20 aa becomes [UNK]; masked residues written as "_" in inputs, mapped to [MASK]|
