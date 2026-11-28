# carregaja-despertador

Mantém o [CarregaJA](https://carregaja.onrender.com) no ar o dia todo.

- O plano gratuito do **Render** desliga o serviço depois de 15 minutos sem visitas, e o primeiro acesso depois disso leva cerca de um minuto.
- O plano gratuito do **Supabase** pausa o banco depois de uma semana sem uso.

O agendamento em [`.github/workflows/despertador.yml`](.github/workflows/despertador.yml) tenta um login com um e-mail que não existe a cada 4 minutos. A tentativa lê o banco, não grava nada e recebe 401. As 750 horas gratuitas por mês do Render bastam para um serviço ligado o mês inteiro.

Para desligar: aba **Actions** → **Despertador** → **Disable workflow**.

O GitHub desativa sozinho agendamentos de repositórios sem commits por 60 dias.
