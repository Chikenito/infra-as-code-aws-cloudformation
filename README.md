# ☁️ Infraestrutura Automatizada com AWS CloudFormation

![AWS](https://img.shields.io/badge/AWS-CloudFormation-orange?style=for-the-badge)
![IaC](https://img.shields.io/badge/Infrastructure%20as%20Code-IaC-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Concluído-green?style=for-the-badge)

---

## 📖 Sobre o Projeto

Este projeto foi desenvolvido como parte de um laboratório prático de **AWS CloudFormation**, com o objetivo de aplicar conceitos de **Infrastructure as Code (IaC)** na criação e gerenciamento de infraestrutura na nuvem AWS.

A proposta é automatizar o provisionamento de recursos, garantindo padronização, escalabilidade e reprodutibilidade de ambientes.

---

## 🎯 Objetivos

- Aplicar conceitos de Infrastructure as Code (IaC)
- Criar infraestrutura automatizada na AWS com CloudFormation
- Entender o uso de templates YAML
- Trabalhar com stacks para provisionamento de recursos
- Documentar boas práticas de cloud computing
- Utilizar GitHub como portfólio técnico

---

## ☁️ O que é AWS CloudFormation?

O AWS CloudFormation é um serviço da AWS que permite modelar e provisionar recursos de infraestrutura utilizando código.

Com ele, é possível criar ambientes completos de forma automatizada através de templates YAML ou JSON, eliminando processos manuais e reduzindo erros operacionais.

---

## 🧠 Conceitos Aplicados

- Infrastructure as Code (IaC)
- Stacks e StackSets
- Templates YAML
- Provisionamento automatizado
- Versionamento de infraestrutura
- Boas práticas de segurança em cloud

---

## 🏗️ Arquitetura Proposta

A infraestrutura pode incluir:

- VPC (Virtual Private Cloud)
- Sub-redes públicas e privadas
- Instâncias Amazon EC2
- Security Groups
- Internet Gateway

📌 (Opcional: adicionar imagem em `/images/arquitetura.png`)

---

## 📄 Exemplo de Template CloudFormation

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Infraestrutura básica com EC2 via CloudFormation

Resources:
  EC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t2.micro
      ImageId: ami-0abcdef1234567890
      Tags:
        - Key: Name
          Value: EC2-CloudFormation
