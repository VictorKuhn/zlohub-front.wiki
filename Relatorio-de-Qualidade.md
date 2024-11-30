# Relatório de Qualidade

## Introdução

A qualidade do código é um dos pilares fundamentais para o sucesso e a longevidade de um projeto. Este relatório detalha as métricas, práticas e resultados que demonstram o cuidado com a manutenibilidade, segurança e eficiência do frontend do ZloHub.

A avaliação foi realizada utilizando ferramentas como **SonarQube** e **Jest**, com foco em métricas de qualidade de código e cobertura de testes.

---

## Métricas de Qualidade

### **1. Quality Gate**
Indica o status geral da qualidade do código, considerando múltiplas métricas como segurança, cobertura de código e duplicação de linhas.

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zlohub-front&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zlohub-front)

Um status positivo demonstra que o código atende aos critérios definidos para segurança, manutenibilidade e ausência de vulnerabilidades críticas.

---

### **2. Linhas Duplicadas**
Avalia o percentual de linhas de código duplicadas no projeto. Manter um baixo índice de duplicação é essencial para garantir a manutenibilidade e evitar redundâncias.

[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zlohub-front&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zlohub-front)

O baixo índice de duplicação reforça o uso de boas práticas como reutilização de componentes e modularização.

---

### **3. Classificação de Segurança**
Avalia o nível de segurança do código. Um bom rating reflete a ausência de vulnerabilidades críticas e uma implementação que segue as melhores práticas.

[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zlohub-front&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zlohub-front)

A aplicação utiliza validações contínuas de tokens JWT, protegendo rotas e garantindo que apenas usuários autorizados acessem funcionalidades restritas.

---

### **4. Manutenibilidade**
Mede a complexidade e facilidade de manutenção do código. Um bom rating significa que o código é bem estruturado e possui poucas dívidas técnicas.

[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zlohub-front&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zlohub-front)

A estrutura organizada em componentes reutilizáveis, aliada à separação de responsabilidades, reduz a complexidade e facilita a adição de novas funcionalidades.

---

### **5. Vulnerabilidades**
Identifica vulnerabilidades no código que poderiam ser exploradas por atacantes. O objetivo é manter este índice o mais próximo de zero.

[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=VictorKuhn_zlohub-front&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=VictorKuhn_zlohub-front)

A ausência de vulnerabilidades críticas reflete o cuidado na implementação e a integração com backends seguros.

---

## Testes e Cobertura

A aplicação foi submetida a testes unitários utilizando o **Jest**, com foco em componentes principais e fluxos críticos. O relatório de cobertura é gerado automaticamente e pode ser visualizado na pasta `coverage` do projeto.

### Destaques dos Testes
- **Cobertura de Testes**:
  - Testes cobrindo interações com componentes principais, como formulários de autenticação e cadastro.
  - Garantia de que os fluxos de navegação e validação de rotas estão funcionando conforme o esperado.
- **Resultados dos Testes**:

![image](https://github.com/user-attachments/assets/d2d71d50-7ba6-4d1a-a01f-89b2bd90a8c7)

---

## Qualidade Geral da Aplicação

O frontend do ZloHub apresenta características que reforçam sua qualidade, como:
- **Responsividade**: Interfaces adaptáveis a diferentes dispositivos.
- **Escalabilidade**: Estrutura modular que facilita a adição de novos componentes e funcionalidades.
- **Segurança**: Implementação cuidadosa de validações e comunicação com backends.
- **Boas Práticas de Código**: Código limpo, reutilizável e seguindo padrões modernos.

Esses aspectos, aliados a métricas sólidas e um ambiente de testes robusto, garantem a confiança no desenvolvimento contínuo e no sucesso do projeto.

---

## Conclusão

As métricas do SonarQube e os resultados dos testes demonstram que o frontend do ZloHub foi desenvolvido com foco em qualidade, segurança e escalabilidade. O uso de ferramentas modernas e práticas de desenvolvimento bem estabelecidas reforçam o compromisso com a excelência.