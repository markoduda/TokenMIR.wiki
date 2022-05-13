`scp -r -J mduda@dialog.uos.de -P2222 helper@kermit103.biologie.uos.de:~/TokenMIR/tb_log ~
`

`python train.py finetune_from_tokens --ds_path=~/data/gtzan_tokens --batch_size=16 --token_sequence_length=1344 --epochs=40 --backbone_path=~/model/pretrain_model_e149.ckpt --learning_rate=2e-5 --gpus=1 --precision=16 --name=first_finetuning --class_weighting=False --ds_size=gtzan`

`python train.py finetune_from_tokens --ds_path=~/data/fma_medium_tokens --batch_size=16 --token_sequence_length=1344 --epochs=40 --backbone_path=~/model/pretrain_model_e149.ckpt --learning_rate=2e-5 --gpus=1 --precision=16 --name=fma_finetuning --class_weighting=True --ds_size=medium`