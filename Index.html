function matchStopIndex(spokenText, minIndex = 0) {
  const cleanSpoken = spokenText
    .toLowerCase()
    .replace(/[()\/\-.,]/g, ' ')
    .replace(/\s+/g, ' ')
    .trim();

  // Common generic words that appear in many stop names
  const ignoreWords = new Set([
    'station', 'metro', 'crossing', 'chowk', 'block', 'marg', 'road',
    'outer', 'ring', 'terminal', 'ext', 'school', 'authority', 'hospital',
    'colony', 'village', 'depot', 'flyover', 'mandir', 'garden', 'hostel',
    'office', 'more', 'vihar', 'nagar', 'enclave'
  ]);

  let bestIdx = -1;
  let bestScore = 0;

  for (let i = minIndex; i < stops.length; i++) {
    const cleanName = stops[i].name
      .toLowerCase()
      .replace(/[()\/\-.,]/g, ' ')
      .replace(/\s+/g, ' ')
      .trim();

    // 1. Direct substring match gets highest priority
    if (cleanSpoken.includes(cleanName) || cleanName.includes(cleanSpoken)) {
      return i;
    }

    // 2. Token match score (ignoring generic words)
    const tokens = cleanName.split(' ').filter(w => w.length > 2 && !ignoreWords.has(w));
    const spokenWords = cleanSpoken.split(' ').filter(w => w.length > 2);

    let score = 0;
    for (const tok of tokens) {
      for (const sw of spokenWords) {
        if (sw === tok) {
          score += tok.length * 2; // exact word match
        } else if (sw.includes(tok) || tok.includes(sw)) {
          score += Math.min(tok.length, sw.length); // partial match
        } else if (tok.length >= 4 && sw.length >= 4 && tok.slice(0, 4) === sw.slice(0, 4)) {
          score += 4; // catches slight spelling differences from voice recognition
        }
      }
    }

    if (score > bestScore) {
      bestScore = score;
      bestIdx = i;
    }
  }

  return bestScore >= 4 ? bestIdx : -1;
}

function startVoiceWizard() {
  listenOnce('Which bus number? Say 192, 254, or 405.', (busSpeech) => {
    let chosen = null;
    if (busSpeech.includes('192') || busSpeech.includes('one nine two') || busSpeech.includes('one ninety two')) chosen = '192';
    else if (busSpeech.includes('254') || busSpeech.includes('two five four') || busSpeech.includes('two fifty four')) chosen = '254';
    else if (busSpeech.includes('405') || busSpeech.includes('four zero five') || busSpeech.includes('four oh five')) chosen = '405';

    if (!chosen) {
      speak('Bus not found. Please say 192, 254, or 405.');
      return;
    }

    document.getElementById('busRoute').value = chosen;
    loadRouteStops();

    listenOnce(`Bus ${chosen}. Tell your starting point.`, (startSpeech) => {
      let sIdx = matchStopIndex(startSpeech, 0);
      if (sIdx === -1) {
        sIdx = 0;
        document.getElementById('heardBox').innerText = `Could not match "${startSpeech}". Defaulting to ${stops[0].name}.`;
      }
      document.getElementById('startStop').value = String(sIdx);

      listenOnce('Tell your ending point.', (endSpeech) => {
        // Only search stops AFTER the starting point (sIdx + 1)
        let eIdx = matchStopIndex(endSpeech, sIdx + 1);

        if (eIdx === -1) {
          document.getElementById('heardBox').innerText =
            `Could not match ending stop "${endSpeech}" after ${stops[sIdx].name}. Try saying it again or pick it manually.`;
          speak('I could not match that ending stop. Please try again.');
          return;
        }

        document.getElementById('endStop').value = String(eIdx);
        demoStep = 0;
        drawSelectedRoute();

        const msg = `Bus ${chosen} from ${stops[sIdx].name} to ${stops[eIdx].name}. Starting live alerts.`;
        document.getElementById('heardBox').innerText = msg;
        speak(msg, () => toggleTracking());
      });
    });
  });
}
