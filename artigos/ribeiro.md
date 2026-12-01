
# Artigo: Diagnóstico de Superaquecimento e Estrangulamento Térmico

- **Autor(a):** Pedro Henrique Ribeiro da Silva
- **Categoria:** Hardware / Sistema Operacional

> **Alerta de Segurança:** Antes de realizar qualquer manutenção interna, desligue o computador, desconecte-o da rede elétrica e aguarde o resfriamento dos componentes. Utilize proteção contra descarga eletrostática (ESD). Evite tocar diretamente nos componentes eletrônicos.

## 1. Sintoma e Diagnóstico Inicial

O computador apresenta lentidão, travamentos, ventoinhas com ruído elevado e temperaturas acima do normal durante o uso. A causa provável é o acúmulo de poeira, falha no sistema de refrigeração ou desgaste da pasta térmica, provocando o estrangulamento térmico (Thermal Throttling).

## 2. Ferramentas e Recursos Necessários

- **Hardware / Bancada:** Pulseira antiestática, pincel macio, ferramentas de manutenção e sistema de refrigeração.
- **Software / Utilitário:** HWiNFO para monitoramento de temperatura, Gerenciador de Tarefas do Windows e BIOS/UEFI.

## 3. Procedimento de Solução (Passo a Passo)

1. Verifique os sintomas apresentados pelo computador, observando lentidão, ruídos e possíveis desligamentos inesperados.

2. Utilize o HWiNFO para monitorar as temperaturas do processador e identificar possíveis sinais de superaquecimento e Thermal Throttling.

   ```powershell
   # Verificar informações básicas do processador
   Get-CimInstance Win32_Processor |
   Select-Object Name, NumberOfCores, MaxClockSpeed
   ```

3. Desligue o equipamento, desconecte-o da energia e realize uma inspeção visual no sistema de refrigeração.

4. Verifique se existem ventoinhas obstruídas, acúmulo de poeira ou problemas na circulação de ar.

5. Realize a limpeza adequada das entradas de ar, ventoinhas e dissipadores, seguindo as recomendações do fabricante.

6. Caso necessário, solicite a um técnico qualificado a avaliação da pasta térmica e da instalação do sistema de refrigeração.

7. Ligue novamente o computador e monitore as temperaturas para verificar se houve melhoria.

## 4. Checklist de Validação (Teste Final)

- [ ] Temperatura do processador dentro dos limites especificados pelo fabricante.
- [ ] Ventoinhas funcionando corretamente.
- [ ] Circulação de ar adequada no gabinete.
- [ ] Ausência de sinais de Thermal Throttling durante o teste.
- [ ] Desempenho do computador normalizado.
- [ ] Sistema funcionando de maneira estável, sem desligamentos inesperados.

## 5. Resultado Esperado

Após o procedimento, o computador deverá apresentar temperaturas adequadas, melhor circulação de ar e desempenho estável, reduzindo a ocorrência de estrangulamento térmico.

## 6. Referência Técnica

- Intel — [What Is Throttling and How Can It Be Resolved?](https://www.intel.com/content/www/us/en/support/articles/000088048/processors.html)
- Intel — [Overheating Symptoms and Troubleshooting](https://www.intel.com/content/www/us/en/support/articles/000005791/processors.html)
