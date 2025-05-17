# News Audio Transcription with Whisper (English and Tamil)

This repository contains scripts to transcribe English and Tamil news audio (MP3) into their respective texts using OpenAI's Whisper model, exporting transcripts to text files. It includes Google Colab notebooks (`transcribe_english_news.ipynb`, `transcribe_tamil_news.ipynb`) and Python scripts (`transcribe_english_news.py`, `transcribe_tamil_news.py`) for flexibility in execution.

## Project Overview

- **Purpose**:
  - **English**: Transcribe English news audio into English text using the `base` Whisper model, optimized for clear English speech.
  - **Tamil**: Transcribe Tamil news audio into Tamil text using the `medium` Whisper model, suitable for multilingual languages like Tamil.
- **Output**: Text files (`transcript.txt` for English, `tamil_transcript.txt` for Tamil) containing transcripts, also printed in the console or notebook.
- **Environment**: Google Colab (for `.ipynb`) or local Python environment (for `.py`).
- **Dependencies**: `openai-whisper`, `ffmpeg`.

## Prerequisites

To run the scripts, you need:

- Audio files:
  - English news MP3 (e.g., `english_news.mp3`).
  - Tamil news MP3 (e.g., `tamil_news.mp3`).
- For `.ipynb`: A Google account for Google Colab.
- For `.py`: Python 3.7+ installed locally.
- Basic familiarity with Python, command-line, or Colab interfaces.

## Setup Instructions

1. **Clone or Download the Repository**:

   - Clone: `git clone <repository-url>`.
   - Or download `transcribe_english_news.ipynb`, `transcribe_tamil_news.ipynb`, `transcribe_english_news.py`, and `transcribe_tamil_news.py`.

2. **Prepare Audio Files**:

   - Ensure you have English and Tamil news MP3 files.
   - For Colab: Upload MP3s to Colab’s `/content/` directory.
   - For local: Place MP3s in the same directory as the `.py` scripts or update file paths.

3. **Choose Execution Method**:

   - Use `.ipynb` files in Google Colab for a cloud-based experience.
   - Use `.py` files locally for offline execution or more control.

## Running the Notebooks (.ipynb)

### Steps for English and Tamil Notebooks

1. **Open in Google Colab**:

   - Go to Google Colab.
   - Click **File &gt; Upload Notebook** and select `transcribe_english_news.ipynb` or `transcribe_tamil_news.ipynb`.
   - Or import from GitHub by selecting **GitHub** and entering the repository URL.

2. **Upload the Audio File**:

   - In Colab’s Files panel (left sidebar), click the folder icon.
   - Upload:
     - `english_news.mp3` for the English notebook.
     - `tamil_news.mp3` for the Tamil notebook.
   - Update the `audio_file` variable in the notebook if the file name differs (e.g., `/content/your_english_news.mp3`).

3. **Run the Notebook**:

   - Click **Runtime &gt; Run all** or press `Ctrl+F9`.
   - Each notebook:
     - Installs `openai-whisper` and `ffmpeg`.
     - Checks for the MP3 file.
     - Transcribes the audio:
       - English: Uses `base` model with default language (English).
       - Tamil: Uses `medium` model with `language="ta"`.
     - Prints the transcript.
     - Saves it to:
       - `/content/transcript.txt` (English).
       - `/content/tamil_transcript.txt` (Tamil).

4. **Download the Transcript**:

   - In the Files panel, right-click the transcript file and select **Download**.
   - Optionally, run `!cat /content/transcript.txt` or `!cat /content/tamil_transcript.txt` to view contents.

## Running the Python Scripts (.py)

### Steps for English and Tamil Scripts

1. **Set Up Local Environment**:

   - Install Python 3.7+ (python.org).
   - Install dependencies:

     ```bash
     pip install openai-whisper
     ```
   - Install `ffmpeg`:
     - **Ubuntu**: `sudo apt update && sudo apt install ffmpeg`
     - **macOS**: `brew install ffmpeg`
     - **Windows**: Download from ffmpeg.org, extract, and add to PATH.

2. **Place the Audio File**:

   - Copy the MP3 to the same directory as the script:
     - `english_news.mp3` for `transcribe_english_news.py`.
     - `tamil_news.mp3` for `transcribe_tamil_news.py`.
   - Or update the `audio_file` variable in the script (e.g., `C:/path/to/your_news.mp3`).

3. **Run the Script**:

   - Open a terminal or command prompt.
   - Navigate to the script’s directory: `cd /path/to/repository`.
   - Run:
     - English: `python transcribe_english_news.py`
     - Tamil: `python transcribe_tamil_news.py`
   - Each script:
     - Checks for the MP3 file.
     - Transcribes using the appropriate Whisper model.
     - Prints the transcript.
     - Saves it to `transcript.txt` (English) or `tamil_transcript.txt` (Tamil).

4. **Verify Output**:

   - Open the transcript file to view the text.
   - The console displays the transcript.

## Example Output

- **English** (e.g., news about a storm):

  ```
  Transcribing audio...
  Transcription completed.
  
  Transcript:
  Storm Boris has brought severe flooding to central Europe, affecting Poland and Austria. Over 10,000 evacuations reported.
  
  Transcript saved to transcript.txt
  ```

- **Tamil** (e.g., news about a storm):

  ```
  Transcribing Tamil audio...
  Transcription completed.
  
  Tamil Transcript:
  தமிழ்நாட்டில் புயல் காரணமாக கனமழை பெய்து வருகிறது. மக்கள் பாதுகாப்பாக இருக்க அரசு எச்சரிக்கை விடுத்துள்ளது.
  
  Transcript saved to tamil_transcript.txt
  ```

## About the Whisper Model

### Overview

OpenAI's **Whisper** is an automatic speech recognition (ASR) model for transcribing and translating audio across \~100 languages, including English and Tamil.

### Models Used

- **English:** `base`:
  - **Why Chosen**: The `base` model (\~74M parameters) is lightweight and accurate for clear English speech, ideal for news audio.
  - **Performance**: Fast and efficient, suitable for Colab’s free tier.
- **Tamil:** `medium`:
  - **Why Chosen**: The `medium` model (\~789M parameters) balances accuracy and efficiency for multilingual languages like Tamil. Trained on \~680,000 hours of multilingual audio, it handles Tamil phonetics and script well.
  - **Performance**: More accurate for Tamil than smaller models, still manageable in Colab.

### Capabilities

- **Transcription**: Converts audio to text in the source language (English to English, Tamil to Tamil).
- **Translation**: Can translate non-English audio to English (optional, via `task="translate"`).
- **Technical Details**:
  - Transformer-based encoder-decoder architecture.
  - Processes audio at 16kHz, splitting into 30-second chunks.
  - Uses `ffmpeg` for audio preprocessing (e.g., MP3 to WAV).
- **Other Models**: `tiny` and `small` are faster but less accurate; `large` is more accurate but resource-intensive.

### Limitations

- Struggles with heavy accents, overlapping speech, or noisy audio.
- Larger models (`medium`, `large`) require more resources than `base`.

## Troubleshooting

- **File Not Found**:
  - **Colab**: Ensure MP3s are uploaded to `/content/` and paths are correct.
  - **Local**: Verify MP3s are in the script’s directory or update paths.
- **Transcription Errors**: Try `model_name="small"` (English) or `model_name="large"` (Tamil) for better accuracy, or ensure audio clarity.
- **Colab Crashes**: Restart runtime (`Runtime > Restart runtime`) and rerun.
- **Local Errors**: Confirm `ffmpeg` is installed and in PATH.
- **Tamil Script Issues**: Ensure UTF-8 encoding support for Tamil characters (தமிழ்).

## Acknowledgments

- OpenAI Whisper for the ASR model.
- Google Colab for the cloud environment.