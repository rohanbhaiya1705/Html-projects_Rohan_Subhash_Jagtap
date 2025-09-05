# Html-projects_Rohan_Subhash_Jagtap
Language Translation Tool

<!DOCTYPE html>
<html lang="en">
<head>
    <!-- Define character encoding and responsive viewport -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Text Translator</title>
    <!-- Internal CSS for styling the translation tool -->
    <style>
        /* Reset default margins and paddings, set global font */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, Helvetica, sans-serif;
        }

        /* Style the body with a gradient background and center content */
        body {
            background: linear-gradient(120deg, #7a6ad8, #b565d4);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 15px;
        }

        /* Container for the main content */
        .wrapper {
            background: #fff;
            border-radius: 12px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 750px;
            padding: 25px;
        }

        /* Style the header section */
        header {
            text-align: center;
            margin-bottom: 25px;
        }

        /* Main title styling */
        h1 {
            color: #222;
            font-size: 2rem;
            margin-bottom: 8px;
        }

        /* Description text styling */
        .subtitle {
            color: #555;
            font-size: 1rem;
        }

        /* Style sections for input and output */
        .input-area, .output-area {
            margin-bottom: 20px;
        }

        /* Layout for language selection dropdowns */
        .lang-options {
            display: flex;
            justify-content: space-between;
            gap: 15px;
            margin-bottom: 15px;
            flex-wrap: wrap;
        }

        /* Style individual language selectors */
        .lang-option {
            flex: 1;
            min-width: 140px;
        }

        /* Label styling for inputs */
        label {
            display: block;
            margin-bottom: 5px;
            font-weight: 500;
            color: #333;
        }

        /* Style dropdowns and text areas */
        select, textarea {
            width: 100%;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 6px;
            font-size: 15px;
            transition: border-color 0.2s, box-shadow 0.2s;
        }

        /* Focus effect for inputs */
        select:focus, textarea:focus {
            outline: none;
            border-color: #7a6ad8;
            box-shadow: 0 0 0 2px rgba(122, 106, 216, 0.3);
        }

        /* Textarea specific styling */
        textarea {
            min-height: 120px;
            resize: vertical;
        }

        /* Style the output display area */
        .translated-text {
            background: #f5f5f5;
            min-height: 120px;
            padding: 12px;
            border-radius: 6px;
            border: 1px solid #e5e5e5;
            font-size: 15px;
            line-height: 1.4;
            white-space: pre-wrap;
        }

        /* Container for action buttons */
        .control-buttons {
            display: flex;
            justify-content: center;
            gap: 12px;
            margin-top: 15px;
        }

        /* General button styling */
        button {
            padding: 10px 20px;
            border: none;
            border-radius: 6px;
            font-size: 15px;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            gap: 6px;
        }

        /* Style the main translate button */
        .translate-button {
            background: linear-gradient(to right, #7a6ad8, #b565d4);
            color: #fff;
            flex: 1;
            max-width: 180px;
            justify-content: center;
        }

        /* Hover effect for translate button */
        .translate-button:hover {
            background: linear-gradient(to right, #6959c7, #a554c3);
            transform: translateY(-1px);
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
        }

        /* Container for utility buttons */
        .extra-buttons {
            display: flex;
            justify-content: flex-end;
            gap: 8px;
            margin-top: 12px;
        }

        /* Style utility buttons */
        .extra-btn {
            background: #eceef1;
            color: #333;
            padding: 7px 12px;
            font-size: 13px;
        }

        /* Hover effect for utility buttons */
        .extra-btn:hover {
            background: #dfe2e7;
        }

        /* Character count display */
        .char-counter {
            text-align: right;
            color: #666;
            font-size: 13px;
            margin-top: 4px;
        }

        /* Notification popup styling */
        .alert {
            position: fixed;
            top: 15px;
            right: 15px;
            padding: 12px 20px;
            background: #28a745;
            color: #fff;
            border-radius: 6px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
            opacity: 0;
            transition: opacity 0.3s;
            z-index: 1000;
        }

        /* Show notification */
        .alert.show {
            opacity: 1;
        }

        /* Responsive design for smaller screens */
        @media (max-width: 600px) {
            .lang-options {
                flex-direction: column;
            }

            .lang-option {
                width: 100%;
            }

            .control-buttons {
                flex-direction: column;
            }

            .translate-button {
                max-width: 100%;
            }
        }
    </style>
</head>
<body>
    <!-- Main container for the translation tool -->
    <div class="wrapper">
        <!-- Header with title and description -->
        <header>
            <h1>Text Translator</h1>
            <p class="subtitle">Instantly translate text across multiple languages</p>
        </header>

        <!-- Input section for source text and language -->
        <div class="input-area">
            <!-- Language selection dropdowns -->
            <div class="lang-options">
                <div class="lang-option">
                    <label for="source-lang">Source Language:</label>
                    <select id="source-lang">
                        <option value="auto">Detect Automatically</option>
                        <option value="en">English</option>
                        <option value="mr">Marathi</option>
                        <option value="es">Spanish</option>
                        <option value="fr">French</option>
                        <option value="de">German</option>
                        <option value="it">Italian</option>
                        <option value="pt">Portuguese</option>
                        <option value="ru">Russian</option>
                        <option value="zh">Chinese</option>
                        <option value="ja">Japanese</option>
                        <option value="ar">Arabic</option>
                    </select>
                </div>
                <div class="lang-option">
                    <label for="target-lang">Target Language:</label>
                    <select id="target-lang">
                        <option value="en">English</option>
                        <option value="mr">Marathi</option>
                        <option value="es">Spanish</option>
                        <option value="fr">French</option>
                        <option value="de">German</option>
                        <option value="it">Italian</option>
                        <option value="pt">Portuguese</option>
                        <option value="ru">Russian</option>
                        <option value="zh">Chinese</option>
                        <option value="ja">Japanese</option>
                        <option value="ar">Arabic</option>
                    </select>
                </div>
            </div>

            <!-- Text input area -->
            <label for="input-text">Enter Text:</label>
            <textarea id="input-text" placeholder="Type text to translate..."></textarea>
            <div class="char-counter"><span id="char-counter">0</span> characters</div>
        </div>

        <!-- Output section for translated text -->
        <div class="output-area">
            <label for="translated-text">Translation:</label>
            <div id="translated-text" class="translated-text">Your translation will appear here...</div>

            <!-- Utility buttons for copy and speak -->
            <div class="extra-buttons">
                <button id="copy-text" class="extra-btn">
                    <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 16 16">
                        <path d="M4 1.5H3a2 2 0 0 0-2 2V14a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V3.5a2 2 0 0 0-2-2h-1v1h1a1 1 0 0 1 1 1V14a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V3.5a1 1 0 0 1 1-1h1v-1z"/>
                        <path d="M9.5 1a.5.5 0 0 1 .5.5v1a.5.5 0 0 1-.5.5h-3a.5.5 0 0 1-.5-.5v-1a.5.5 0 0 1 .5-.5h3zm-3-1A1.5 1.5 0 0 0 5 1.5v1A1.5 1.5 0 0 0 6.5 4h3A1.5 1.5 0 0 0 11 2.5v-1A1.5 1.5 0 0 0 9.5 0h-3z"/>
                    </svg>
                    Copy
                </button>
                <button id="speak-text" class="extra-btn">
                    <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" fill="currentColor" viewBox="0 0 16 16">
                        <path d="M11.536 14.01A8.473 8.473 0 0 0 14.026 8a8.473 8.473 0 0 0-2.49-6.01l-.708.707A7.476 7.476 0 0 1 13.025 8c0 2.071-.84 3.946-2.197 5.303l.708.707z"/>
                        <path d="M10.121 12.596A6.48 6.48 0 0 0 12.025 8a6.48 6.48 0 0 0-1.904-4.596l-.707.707A5.483 5.483 0 0 1 11.025 8a5.483 5.483 0 0 1-1.61 3.89l.706.706z"/>
                        <path d="M8.707 11.182A4.486 4.486 0 0 0 10.025 8a4.486 4.486 0 0 0-1.318-3.182L8 5.525A3.489 3.489 0 0 1 9.025 8 3.49 3.49 0 0 1 8 10.475l.707.707zM6.717 3.55A.5.5 0 0 1 7 4v8a.5.5 0 0 1-.812.39L3.825 10.5H1.5A.5.5 0 0 1 1 10V6a.5.5 0 0 1 .5-.5h2.325l2.363-1.89a.5.5 0 0 1 .529-.06z"/>
                    </svg>
                    Speak
                </button>
            </div>
        </div>

        <!-- Translate button -->
        <div class="control-buttons">
            <button id="translate-button" class="translate-button">
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" viewBox="0 0 16 16">
                    <path d="M4.545 6.714 4.11 8H3l1.862-5h1.284L8 8H6.833l-.435-1.286H4.545zm1.634-.736L5.5 3.956h-.049l-.679 2.022H6.18z"/>
                    <path d="M0 2a2 2 0 0 1 2-2h7a2 2 0 0 1 2 2v3h3a2 2 0 0 1 2 2v7a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2v-3H2a2 2 0 0 1-2-2V2zm2-1a1 1 0 0 0-1 1v7a1 1 0 0 0 1 1h7a1 1 0 0 0 1-1V2a1 1 0 0 0-1-1H2zm7.138 9.995c.193.301.402.583.63.846-.748.575-1.673 1.001-2.768 1.292.178.217.451.635.555.867 1.125-.359 2.08-.844 2.886-1.494.777.665 1.739 1.165 2.93 1.472.133-.254.414-.673.629-.89-1.125-.253-2.057-.694-2.82-1.284.681-.747 1.222-1.651 1.621-2.757H14V8h-3v1.047h.765c-.318.844-.74 1.546-1.272 2.13a6.066 6.066 0 0 1-.415-.492 1.988 1.988 0 0 1-.94.31z"/>
                </svg>
                Translate
            </button>
        </div>
    </div>

    <!-- Notification popup -->
    <div id="alert" class="alert">Text copied!</div>

    <!-- JavaScript for interactivity -->
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            // Initialize DOM elements
            const inputText = document.getElementById('input-text');
            const translatedText = document.getElementById('translated-text');
            const sourceLang = document.getElementById('source-lang');
            const targetLang = document.getElementById('target-lang');
            const translateButton = document.getElementById('translate-button');
            const copyText = document.getElementById('copy-text');
            const speakText = document.getElementById('speak-text');
            const charCounter = document.getElementById('char-counter');
            const alert = document.getElementById('alert');

            // Update character count on input
            inputText.addEventListener('input', () => {
                charCounter.textContent = inputText.value.length;
            });

            // Handle translation button click
            translateButton.addEventListener('click', () => {
                const text = inputText.value.trim();
                if (!text) {
                    translatedText.textContent = "Please enter text to translate.";
                    return;
                }

                translatedText.textContent = "Translating...";
                translateButton.disabled = true;

                // Simulate translation with mock API
                mockTranslate(text, sourceLang.value, targetLang.value)
                    .then(result => {
                        translatedText.textContent = result;
                        translateButton.disabled = false;
                    })
                    .catch(error => {
                        translatedText.textContent = "Error during translation.";
                        console.error("Translation error:", error);
                        translateButton.disabled = false;
                    });
            });

            // Copy translated text to clipboard
            copyText.addEventListener('click', () => {
                const text = translatedText.textContent;
                if (text && text !== "Your translation will appear here..." && text !== "Translating...") {
                    navigator.clipboard.writeText(text)
                        .then(() => showAlert("Text copied!"))
                        .catch(err => {
                            console.error('Copy failed:', err);
                            showAlert("Copy failed.");
                        });
                }
            });

            // Speak translated text
            speakText.addEventListener('click', () => {
                const text = translatedText.textContent;
                if (text && text !== "Your translation will appear here..." && text !== "Translating...") {
                    const utterance = new SpeechSynthesisUtterance();
                    utterance.text = text;
                    utterance.lang = targetLang.value || 'en-US';
                    utterance.volume = 1;
                    utterance.rate = 1;
                    utterance.pitch = 1;
                    window.speechSynthesis.speak(utterance);
                }
            });

            // Display notification
            function showAlert(message) {
                alert.textContent = message;
                alert.classList.add('show');
                setTimeout(() => alert.classList.remove('show'), 2000);
            }

            // Mock translation function
            function mockTranslate(text, source, target) {
                return new Promise((resolve) => {
                    setTimeout(() => {
                        const translations = {
                            'en': {
                                'es': 'Hola, texto traducido.',
                                'fr': 'Bonjour, texte traduit.',
                                'de': 'Hallo, übersetzter Text.',
                                'it': 'Ciao, testo tradotto.',
                                'pt': 'Olá, texto traduzido.',
                                'ru': 'Привет, переведенный текст.',
                                'zh': '你好，翻译文本。',
                                'ja': 'こんにちは、翻訳されたテキスト。',
                                'ar': 'مرحبا، نص مترجم.'
                            },
                            'es': {
                                'en': 'Hello, translated text.',
                                'fr': 'Bonjour, texte traduit.',
                                'de': 'Hallo, übersetzter Text.'
                            },
                            'fr': {
                                'en': 'Hello, translated text.',
                                'es': 'Hola, texto traducido.',
                                'de': 'Hallo, übersetzter Text.'
                            }
                        };

                        let result = `[${target.toUpperCase()}] Translation: ${text}`;
                        if (translations[source] && translations[source][target]) {
                            result = translations[source][target];
                        } else if (source === 'auto' && translations['en'][target]) {
                            result = translations['en'][target];
                        }
                        resolve(result);
                    }, 1000);
                });
            }
        });
    </script>
</body>
</html>
