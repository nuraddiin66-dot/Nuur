# Nuur
An AI agent that replies to new enquiries instantly, asks the right questions and books qualified leads into your calendar, so you stop losing customers to slow replies.
<script>
(function(){
  var f = document.getElementById('f');
  var m = document.getElementById('msg');
  var s = document.getElementById('s');
  // Replace YOUR_FORM_ID with your actual endpoint ID
  var endpoint = 'https://formspree.io/f/YOUR_FORM_ID';

  function say(t) { m.textContent = t; }

  f.addEventListener('submit', async function(ev) {
    ev.preventDefault();
    s.disabled = true;
    say('Saving…');

    var payload = {
      name: f.n.value.trim(),
      email: f.e.value.trim(),
      business: f.b.value.trim(),
      volume: f.v.value,
      submittedAt: new Date().toISOString()
    };

    try {
      var res = await fetch(endpoint, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Accept': 'application/json'
        },
        body: JSON.stringify(payload)
      });

      if (!res.ok) throw new Error('Request failed');
      f.reset();
      say('You are on the list. Thank you.');
    } catch (err) {
      say('Could not save. Please try again.');
      s.disabled = false;
    }
  });
})();
</script>
