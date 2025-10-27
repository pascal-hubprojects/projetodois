Utilizaremos o mesmo grupo de recursos do [projetoum](https://github.com/pascal-hubprojects/projetoum): 

<img width="1324" height="461" alt="image" src="https://github.com/user-attachments/assets/4c3d592f-5beb-4680-95e3-6249379135a9" />

Criaremos um Hub no AI Foundry:

<img width="1243" height="361" alt="image" src="https://github.com/user-attachments/assets/583d57ee-f6b2-4063-b9cc-5a833d55da07" />

Dentro do Azure AI Foundry, criamos o projeto:

<img width="1439" height="664" alt="image" src="https://github.com/user-attachments/assets/a96d0666-bad2-4d48-a458-56dc23ed3d6e" />

Fazemos o deploy do modelo de Text Embedding:

<img width="1580" height="376" alt="image" src="https://github.com/user-attachments/assets/c3432142-ea6f-4999-a758-96767d035272" />

Para inclusão de modelos de Chat, será necessário quota para deploy:

<img width="643" height="829" alt="image" src="https://github.com/user-attachments/assets/af0ee28f-a469-4c40-a612-b1218932c6ae" />


Após o deploy,será necessário criar um índice para o projeto de forma a indexar o conteúdo dos pdfs que serão disponibilizados para a LLM utilizar como contexto.

Para a criação desses índices, são necessários dois recursos: Azure AI Search e Azure OpenAI Service (no caso do modelo a ser utilizado pertencer à OpenAI, como ChatGPT)

Quando ambos os serviços estiverem conectados, ao questionar o modelo sobre algum conceito incluso em algum dos pdfs utilizados (e indexados pelo AI Search), este irá fazer referências aos documentos na saída/output.

Futuramente, poderá disponibilizar essa interação realizando um deploy como web app, gerando um endpoint para tal.
