📝 Desenvolvimento de Formulários 
🎯Objetivos de Aprendizagem 
Ao final desta prática, você será capaz de:

✅🛠️ Criar formulários HTML estruturados e semânticos

✅🧩 Implementar diferentes tipos de input apropriados

✅📋 Usar elementos de seleção (select, radio, checkbox)

✅✅ Aplicar validação HTML5 em formulários

✅🔖 Organizar formulários com fieldset e legend

✅♿ Implementar acessibilidade em formulários

✅🎯 Criar experiência de usuário intuitiva

✅🌐 Estruturar navegação entre múltiplas páginas

📌 Enunciado da Prática 3 
🎯🎉 Objetivo 🎉🎯
Implementar formulários interativos no site da Padaria do Bairro para estabelecer comunicação direta com os clientes, coletando informações de contato, pedidos especiais, feedback e cadastros de forma organizada e acessível.

🏠 Cenário 
A Padaria do Bairro agora possui um site visualmente atrativo. O proprietário deseja:

🗣️ Interagir com os clientes

🍰 Receber pedidos personalizados

💬 Coletar feedback

📞 Criar um canal de comunicação eficiente

⚙️ O desafio é criar formulários que sejam:
🖱️✨ Fáceis de usar

♿💙 Acessíveis

🎯👌 Adequados às diferentes necessidades de interação

🛠️ Especificações Técnicas 
1️⃣📞 Formulário de Contato Geral
Campos: Nome, Email, Telefone, Assunto, Mensagem

Validações: Email e campos obrigatórios

Outros elementos:

✍️ textarea para mensagem detalhada

▶️ Botão de envio com texto descritivo

🎂 Formulário de Pedidos Especiais
Campos do cliente: Nome, Telefone, Email

Tipo de produto: 🍰 Bolo, 🥧 Torta, 🥐 Salgados (seleção)

Sabor/Recheio: Lista de opções disponíveis

Data de entrega: 📅 Campo de data

Observações especiais: 📝 textarea

Orçamento aproximado: 💰 Campo numérico

💬 Formulário de Feedback
Nome do cliente: Opcional

Produto/Serviço avaliado: Lista de seleção

Avaliação: ⭐ radio buttons (Excelente, Bom, Regular, Ruim)

Comentários: 📝 textarea

Permissões:

👍 Recomendaria para amigos: checkbox

📰 Autoriza publicação do depoimento: checkbox

🆕 Formulário de Cadastro/Newsletter
Dados pessoais: 🧑 Nome completo, 📧 Email, 📞 Telefone

Data de nascimento: 🎂 Campo de data

Endereço: 🏠 Rua, Número, Bairro, CEP

Preferências: ✅ checkboxes para tipos de produtos

Termos:

📩 Aceita receber promoções: checkbox obrigatório

✅ Aceita os termos de uso: checkbox obrigatório

📚 Atividades para Entrega
📝✉️ Atividade 1: Formulário de Contato Geral
Formulário completo com todos os campos

HTML semântico com labels apropriados

Validação de campos obrigatórios

Layout organizado e intuitivo

Campos obrigatórios:

👤 Nome completo (input text, required)

📧 Email (input email, required)

📋 Assunto (select com opções)

✍️ Mensagem (textarea, required, mínimo 10 caracteres)

Campo opcional:

📞 Telefone (input tel, com pattern)

Opções de assunto:

ℹ️ Informações gerais

⚠️ Reclamação

💡 Sugestão

🌟 Elogio

🎂 Pedido especial

❓ Outros

📝🎂 Atividade 2: Formulário de Pedidos Especiais
Formulário de encomendas personalizadas

Campos de seleção para tipos e sabores

Campo de data para entrega

Validação apropriada

Seção 1 - Dados do Cliente:

👤 Nome completo (required)

📞 Telefone (required, com pattern)

📧 Email (required)

Seção 2 - Detalhes do Pedido:

🍰 Tipo de produto (radio buttons): Bolo, Torta, Salgados

🍫 Sabor/Recheio (select): Chocolate, Morango, Baunilha, etc.

📏 Tamanho (radio buttons): Pequeno, Médio, Grande

📅 Data de entrega (input date, required)

Seção 3 - Informações Adicionais:

📝 Observações especiais (textarea)

💵 Orçamento máximo (input number)

📝💬 Atividade 3: Formulário de Feedback
Sistema de avaliação com radio buttons

Seleção de produto/serviço

Campo para comentários

Checkboxes para permissões

Campos do Formulário:

👤 Nome (opcional, input text)

📧 Email (opcional, input email)

🍞 Produto/Serviço (select, required):

🥖 Pães tradicionais

🍰 Doces e bolos

🥐 Salgados

👥 Atendimento

🏠 Ambiente

💲 Preços

Avaliação Geral (radio buttons, required):

🌟 Excelente

👍 Bom

😐 Regular

👎 Ruim

️✍ Comentários (textarea, com placeholder)

👍 Recomendaria para amigos? (checkbox)

📰 Autoriza publicação do depoimento? (checkbox)

📝🆕 Atividade 4: Formulário de Cadastro/Newsletter
Formulário completo de cadastro

Campos de endereço organizados

Checkboxes para preferências e termos

Validação de dados pessoais

Seção 1 - Dados Pessoais:

👤 Nome completo (required)

📧 Email (required, tipo email)

📞 Telefone (required, com pattern)

🎂 Data de nascimento (input date)

Seção 2 - Endereço:

🏠 Rua (required)

🔢 Número (required, tipo number)

🏘️ Bairro (required)

📮 CEP (required, pattern="[0-9]{5}-[0-9]{3}")

Seção 3 - Preferências:
Tipos de produtos favoritos (checkboxes múltiplos):

🥖 Pães artesanais

🍰 Doces e bolos

🥐 Salgados

🥗 Produtos diet/light

🌾 Produtos integrais

Seção 4 - Termos:

📩 Aceita receber promoções por email (checkbox required)

✅ Aceita os termos de uso (checkbox required)
