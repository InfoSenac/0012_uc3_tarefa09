# Utilizando os sinais sonoros da BIOS para diagnosticar falhas de hardware

- **Autor(a):** Helvecio
- **Categoria:** Manutenção de Hardware

> **Alerta de Segurança:** Garanta que o computador esteja ligado a um aparelho de som para ouvir os sinais sonoros da BIOS. 

Explique como identificar dispositivos com falha (Código 10, Código 43) no Gerenciador de Dispositivos, reverter drivers problemáticos e obter pacotes oficiais do fabricante.

## 1. Sintoma e Diagnóstico Inicial

Quando o usuário liga uma máquina, a tela da BIOS aparece e são reproduzidos sons de erro, isso é o sinal de que há algum problema de hardware (sinal sonoros é gerado pelo POST - Power On Self Test. O nome POST significa "auto-teste de inicialização" e é um processo que ocorre quando o computador é ligado, verificando se os componentes essenciais estão funcionando corretamente antes de iniciar o sistema operacional).

Para cada peça os causadores das falhas podem ser:
- **Memória RAM:** má conexão, falha de contato, falha de pentes ou slots.
- **Placa de vídeo:** falha de contato, falha de encaixe, falha de placa ou slot.
- **Placa-mãe:** falha de contato, falha de encaixe, falha de placa ou slot, falha de BIOS, falha de processador.

## 2. Ferramentas e Recursos Necessários

- **Hardware / Bancada:** Ex.: Limpa-contatos, luvas, óculos EPI, pulseira ESD, manual do fabricante dos componentes.
- **Software / Utilitário:** Ex.: não se aplica.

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

> NOTA: Antes de cada processo de remoção ou limpeza, desligueo o computador e o desplugue da tomada e segure o botão de desligamento por alguns segundos para que a energia residual seja dissipada.\
> Para a limpeza dos contatos, utilize um pano limpo e alcool isopropílico, evitando o uso de objetos metálicos que possam danificar os componentes.

### Memória RAM, passo a passo

- desligue o PC da tomada
- remova os pentes de memória
- limpe os contatos com um pano limpo e álcool isopropílico
- encaixe novamente

### Placa de vídeo

- desligue o PC da tomada
- remova a placa de vídeo
- verifique o encaixe no slot da placa-vídeo
- limpe os contatos e confira os cabos de energia e o monitor.
- encaixe novamente

### Processador e BIOS

- desligue o PC da tomada
- remova o processador
- revise o encaixe da CPU e do cooler 
- verifique se há algum pino torto ou danificado no processador
- limpe os contatos e confira o encaixe do cooler
- ligue o PC e verifique se o cooler está funcionando corretamente
- resete a BIOS para o padrão de fábrica.

## 4. Checklist de Validação (Teste Final)

- Teste um pente por vez ou em outro slot (para RAM).
- Teste a placa de vídeo em outro slot ou em outro computador. (para placa de vídeo).
- Teste o processador em outro slot ou em outro computador.(para processador).
- Conecte o computador a um aparelho de som para ouvir os sinais sonoros da BIOS.
- Conecte os componentes novamente e ligue o computador.
- Verifique se os bipes de erro foram resolvidos.
- Caso o problema persista, utilize de ferramentas de diagnóstico mais avançadas.