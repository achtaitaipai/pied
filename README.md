# Pied

Trace un trait, il finira en pied : <https://achtaitaipai.github.io/pied/>

Un petit réseau de neurones (LSTM, à la manière de [Sketch-RNN](https://arxiv.org/abs/1704.03477)) entraîné uniquement sur des pieds. Il tourne entièrement dans la page : rien de ce qui est dessiné n'est envoyé.

## Données

Entraîné sur les dessins « foot » (et, pour reconnaître ce qui n'est pas un pied, sur 48 autres catégories) de [Quick, Draw!](https://github.com/googlecreativelab/quickdraw-dataset), mis à disposition par Google sous licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.fr). Dessins remis à l'échelle, simplifiés et augmentés pour l'entraînement.
