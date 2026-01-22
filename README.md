# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

**Data:** 22/01/2026  
**Empresa:** Abstergo Industries  


---

## Introdução

Este relatório apresenta a proposta de implementação de serviços em nuvem na empresa **Abstergo Industries**, que atualmente não possui nenhuma infraestrutura cloud e atua como um **hub de distribuição**, comunicando-se com diversas empresas parceiras.

O objetivo do projeto é selecionar e implementar **três serviços da AWS** com foco em **redução imediata de custos operacionais, aumento da escalabilidade e melhoria da confiabilidade dos sistemas**, além de preparar a empresa para crescimento futuro.

---

## Contexto da Empresa

A Abstergo Industries opera como um centro de integração e distribuição de dados entre múltiplas empresas. Atualmente, toda a infraestrutura é local (on-premises), o que gera desafios como:

- Alto custo com servidores físicos  
- Manutenção constante de hardware  
- Risco elevado de indisponibilidade  
- Dificuldade para escalar conforme a demanda  
- Falta de redundância e backup automatizado  

A adoção da computação em nuvem surge como solução estratégica para modernização da operação.

---

## Descrição do Projeto

O projeto foi dividido em três etapas, cada uma contemplando a implementação de um serviço essencial da AWS.

---

### Etapa 1 – Amazon EC2 (Elastic Compute Cloud)

- **Nome da ferramenta:** Amazon EC2  
- **Foco da ferramenta:** Hospedagem de servidores e aplicações  
- **Descrição do caso de uso:**  

Atualmente, os sistemas da empresa rodam em servidores físicos locais. A proposta é migrar essas aplicações para instâncias EC2, permitindo:

- Redução de custos com compra e manutenção de hardware  
- Escalabilidade sob demanda  
- Alta disponibilidade com múltiplas zonas de disponibilidade  
- Pagamento apenas pelo tempo de uso  

**Ganho para a empresa:**  
Redução significativa de custos de infraestrutura e maior flexibilidade operacional.

---

### Etapa 2 – Amazon S3 (Simple Storage Service)

- **Nome da ferramenta:** Amazon S3  
- **Foco da ferramenta:** Armazenamento seguro e escalável de dados  
- **Descrição do caso de uso:**  

A empresa lida com grande volume de arquivos (relatórios, integrações, logs, documentos de parceiros). O uso do Amazon S3 permitirá:

- Centralizar o armazenamento na nuvem  
- Alta durabilidade dos dados  
- Backup automático  
- Redução de risco de perda de dados  
- Fácil integração com outros serviços AWS  

**Ganho para a empresa:**  
Maior segurança da informação e redução de custos com servidores de arquivos.

---

### Etapa 3 – AWS Lambda

- **Nome da ferramenta:** AWS Lambda  
- **Foco da ferramenta:** Execução de código sem necessidade de servidor  
- **Descrição do caso de uso:**  

Como a empresa atua como hub de comunicação entre várias organizações, existem diversos processos automáticos, como:

- Processamento de dados recebidos  
- Validações de arquivos  
- Integrações entre sistemas  
- Geração de relatórios  

Com o AWS Lambda, esses processos podem ser automatizados sem manter servidores ativos continuamente.

**Ganho para a empresa:**  
- Redução de custos com servidores ociosos  
- Cobrança apenas por execução  
- Maior eficiência operacional  
- Facilidade para escalar integrações  

---

## Conclusão

A implementação dos serviços **Amazon EC2, Amazon S3 e AWS Lambda** proporcionará à empresa **Abstergo Industries** uma redução direta de custos com infraestrutura física, além de ganhos significativos em:

- Escalabilidade  
- Segurança dos dados  
- Disponibilidade dos sistemas  
- Automação de processos  
- Modernização tecnológica  

Recomenda-se a continuidade da adoção de soluções em nuvem e a expansão futura para outros serviços AWS, como RDS, CloudWatch e IAM.

---

## Anexos

- Documentação oficial Amazon EC2:  
  https://docs.aws.amazon.com/pt_br/ec2/

- Documentação oficial Amazon S3:  
  https://docs.aws.amazon.com/pt_br/s3/

- Documentação oficial AWS Lambda:  
  https://docs.aws.amazon.com/pt_br/lambda/

- Visão geral sobre computação em nuvem AWS:  
  https://aws.amazon.com/pt/what-is-cloud-computing/

- Arquitetura de referência AWS:  
  https://aws.amazon.com/pt/architecture/

---