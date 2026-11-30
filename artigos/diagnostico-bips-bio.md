# Título Técnico do Diagnóstico ou Reparo

- **Autor(a):** Helvecio
- **Categoria:** Sistema Operacional

> **Alerta de Segurança:** Garanta que o computador esteja ligado a um aparelho de som para ouvir os sinais sonoros da BIOS. 

Explique como identificar dispositivos com falha (Código 10, Código 43) no Gerenciador de Dispositivos, reverter drivers problemáticos e obter pacotes oficiais do fabricante.

## 1. Sintoma e Diagnóstico Inicial

Quando o usuário liga uma máquina, a tela da BIOS aparece e são reproduzidos sons de erro, isso é o sinal de que há algum problema de hardware.

## 2. Ferramentas e Recursos Necessários

- **Hardware / Bancada:** Ex.: Multímetro, pulseira ESD, pendrive bootável ou "Não se aplica (procedimento lógico)"
- **Software / Utilitário:** Ex.: Prompt de Comando (Admin), Gerenciador de Dispositivos, HWiNFO

### **Significados comuns atribuídos à cada bipe**

- 1 bip curto: inicialização normal (POST OK).
- 1 bip longo: falha de refresh (memória RAM ou placa-mãe).
- 1 bip longo + 2 ou 3 curtos: falha na placa de vídeo ou mau contato.
- 2 bips curtos: falha geral (memória RAM ou placa-mãe).
- 2 bips longos: erro de paridade na memória RAM.
- 3 bips longos: falha nos primeiros 64 KB da memória RAM.
- 5 bips: erro no processador ou encaixe incorreto.
- 7 bips: erro de interrupção do processador.
- 8 bips: erro na memória de vídeo ou placa de vídeo.
- 10 bips: falha na memória CMOS ou placa-mãe.

## 3. Procedimento de Solução por componente (Passo a Passo)

### Memória RAM
1. Primeiro passo objetivo.
- desligue o PC da tomada, 
remova os pentes, 
limpe os contatos e 
encaixe novamente. 
- Placa de vídeo: verifique o encaixe no slot, limpe os contatos e confira os cabos de energia e o monitor.
- Processador e BIOS: revise o encaixe da CPU, o cooler e tente resetar a BIOS para o padrão de fábrica.
2. Segundo passo objetivo.

    ```bash
    # Insira aqui o comando de diagnóstico/reparo (apague este bloco se o procedimento for 100% visual)
    ```

3. Terceiro passo objetivo.

## 4. Checklist de Validação (Teste Final)

-   Critério técnico 1 que comprova o funcionamento normal
- Teste um pente por vez ou em outro slot (para RAM).

-   Critério técnico 2 que comprova a estabilidade do sistema
