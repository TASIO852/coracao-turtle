# Coração com python

<!-- ficha-fase0:inicio -->
## Ficha do projeto

| | |
| --- | --- |
| **O que é** | Desenho animado de um coração com turtle, empacotável como `.exe` com PyInstaller. |
| **Tipo** | Projeto pessoal |
| **Tecnologias** | Python, turtle, PyInstaller |
| **Período** | 11/2022 |
| **Como rodar** | `python src/coracao.py`. Para gerar o executável: `pyinstaller coracao.spec`. |
| **Decisão (revisão 2026)** | Arquivar. |
<!-- ficha-fase0:fim -->

<!-- estrutura:inicio -->
## Estrutura

```text
Coracao/
├── src/coracao.py     # desenho com turtle
├── assets/coracao.png # imagem do resultado
├── coracao.spec       # configuração do PyInstaller
├── doc/
└── README.md
```

## Como rodar

```bash
python -m venv .venv
.venv\Scripts\activate          # no Linux ou macOS: source .venv/bin/activate
pip install -r requirements.txt
python src/coracao.py
pyinstaller coracao.spec     # gera dist/coracao.exe
```
<!-- estrutura:fim -->

---

- Rode o script de teste logo apos crie o seu ponto .exe pra ele abrir

```
pip install -U pyinstaller
```

- Abra uma janela de prompt de comando/shell e navegue até o diretório onde seu arquivo .py está localizado e crie seu aplicativo com icone que esta no mesmo diretorio com o seguinte comando:

```
# pyinstaller coracao.py -i nome_da_imagem
```

- Seu aplicativo empacotado agora deve estar disponível na pasta dist com o .exe

#### icone opcional

- Depois crie um atalho na area de trabalho e mude o ícone com esse [tuturial](https://support.microsoft.com/pt-br/topic/c%C3%B3mo-personalizar-los-iconos-del-escritorio-ecb081ab-7010-c4ac-4d63-710722de0205#:~:text=Para%20alterar%20um%20%C3%ADcone%20a%20partir%20do%20acesso%20direto%20da,Atalho%2C%20clique%20em%20Alterar%20%C3%8Dcone.) coloque um icone de sua preferencia ou use um padrao do windows (eu escolhi a estrela)
