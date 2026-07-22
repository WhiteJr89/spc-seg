# ESPECIFICAÇÃO DO MVP

## REGRA PERMANENTE

Tudo precisa funcionar primeiro no celular.

## 1. O PROBLEMA

Ao receber pedidos de cotação de seguro de automóvel pelo WhatsApp, a corretora precisa digitar novamente os dados no sistema de multicálculo.
Essa transferência de informações, incluindo textos e fotos de documentos, leva de 5 a 10 minutos por cotação.
Esse tempo tira o foco da corretora da prospecção de novos clientes e da gestão da carteira atual.

## 2. QUEM USA

A única usuária é a própria corretora. Ela quer enviar um link reutilizável ao cliente, receber o pedido preenchido e conferido em uma tela organizada, e então copiar os dados para o multicálculo.

## 3. O QUE A PESSOA FAZ HOJE, sem o meu sistema

A corretora recebe pelo WhatsApp informações digitadas e fotos da CNH e do documento do veículo. Depois abre a plataforma de multicálculo e preenche manualmente dados pessoais, do veículo, de perfil e de coberturas. Entre os dados estão nome, CPF, data de nascimento, estado civil, veículo, ano, placa, chassi, estacionamento em casa e no trabalho, tipo de utilização do veículo, condutor principal, outros condutores de 18 a 25 anos, coberturas e assistência 24 horas.

## 4. O QUE É SUCESSO

Em um pedido de cotação de seguro de automóvel, a corretora deve conseguir abrir, conferir e começar a preencher o multicálculo em até 3 minutos; o cliente deve conseguir preencher e enviar o formulário pelo celular em até 5 minutos.

## 5. A FEATURE DE IA

A inteligência artificial será usada apenas, mais para a frente, para ler as fotos da CNH e do documento do veículo enviadas no formulário e sugerir o preenchimento dos campos; a corretora confere antes de salvar.

## 6. FORA DE ESCOPO

- Gerar cotações dentro das seguradoras.
- Integração automática com a plataforma de multicálculo.
- Prospecção de novos clientes.
- Gestão de renovações de apólice.
- Consórcios e outros tipos de seguro.
- Aviso automático pelo WhatsApp.
- Link exclusivo para cada cliente.
- A funcionalidade de IA nesta primeira etapa de dez dias.

## 7. CASOS DE BORDA

- Enviar um pedido vazio, sem nenhum dado: o sistema não deve salvar e deve informar que o formulário precisa ser preenchido.
- Informar uma quantidade zero ou negativa de condutores adicionais de 18 a 25 anos: o sistema não deve aceitar o valor e deve pedir uma quantidade válida.
- Deixar um nome obrigatório em branco: o sistema não deve enviar nem salvar o pedido e deve indicar o campo nome.
- Dar dois toques rápidos no botão de salvar/enviar: o sistema deve criar apenas um pedido e ignorar o segundo toque.
