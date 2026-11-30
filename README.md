# Sistema Especialista para Triagem Inicial de Sintomas Respiratórios
Protótipo acadêmico desenvolvido em Python e Streamlit. O sistema recebe respostas sobre sintomas, verifica sinais de alerta e aplica regras IF–THEN para apresentar possíveis padrões de associação.

# Instalação
Instalar o Python
Acesse o site oficial: https://www.python.org/downloads/windows/.
Baixe uma versão compatível do Python.

Baixar o projeto
O projeto pode ser obtido diretamente pelo GitHub.
Opção 1 – Clonar o repositório

Criar um ambiente virtual
Dentro da pasta do projeto, execute:
python -m venv venv
Ative o ambiente virtual:
venv\Scripts\activate

Instalar as dependências
Com o ambiente virtual ativado, execute:
pip install -r requirements.txt
Esse comando instala as bibliotecas necessárias para executar a aplicação.

Execução da aplicação
Com as dependências instaladas e o ambiente virtual ativado, execute:
streamlit run app.py

Após a execução, o Streamlit disponibilizará um endereço local
Abra o endereço em um navegador para acessar a aplicação.
Para encerrar a execução, pressione Ctrl + C no terminal.

Realização dos testes automatizados
O projeto possui testes automatizados implementados com a biblioteca unittest, do próprio Python.
Para executar os testes, abra outro terminal na pasta do projeto ou encerre a aplicação e execute:
python -m unittest testes -v
O comando executa os testes automatizados definidos no arquivo testes.py e apresenta os resultados individualmente no terminal.

Os testes verificam o funcionamento das regras de associação, das regras de segurança, a identificação de alertas simultâneos e o tratamento de entradas inconclusivas.
Ao final da execução, o terminal apresenta um resumo contendo a quantidade de testes realizados e o resultado da suíte.

# Streamlit Community Cloud
O protótipo está disponibilizado ao público através do seguinte link: https://sistema-triagem-respiratoria.streamlit.app/

## Aviso importante
Este projeto é exclusivamente um protótipo acadêmico. Não diagnostica, não prescreve tratamento e não substitui avaliação profissional. As regras são ilustrativas e precisam ser revisadas e validadas por profissional de saúde e pelo orientador antes de qualquer uso fora de testes acadêmicos. Não use o resultado para decidir se deve ou não procurar atendimento.

## Arquivos
- `app.py`: interface e formulário.
- `regras.py`: base de conhecimento e motor de inferência.
- `testes.py`: testes automatizados simples.
- `requirements.txt`: dependências.
