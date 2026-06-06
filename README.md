# Mudanzas-mudateyaimport { Resend } from 'resend';

const resend = new Resend('re_LZREVJse_JizHKSWTNhLtLa2328cRmMes');

resend.emails.send({
  from: 'onboarding@resend.dev',
  to: 'mudanzasmudateya@gmail.com',
  subject: 'Hello World',
  html: '<p>Congrats on sending your <strong>first email</strong>!</p>'
});
