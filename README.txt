PDF to Audiobook Experiments
============================

This repository contains two Jupyter notebooks that use TTS AI models for converting academic PDFs into spoken audios. First we use Koroko for locally downloading a mode for free use, then we use OpenAI API.

Workflow:
1. Load a PDF.
2. Extract text with pypdf.
3. Split large documents into manageable chunks.
4. Generate speech from the extracted text.
5. Save the result as audio files.

NOTEBOOKS
---------

1. Kokoro TTS Notebook
- Extracts text from PDFs.
- Splits long PDFs into chunks (~100,000 characters).
- Generates speech using Kokoro.
- Exports audio as WAV files.

Dependencies:
- pykokoro
- soundfile
- pypdf
- en_core_web_sm (spaCy model)

Output:
- book_1.wav
- book_2.wav
- etc.

Voice:
- bm_george

Language:
- en-us

2. OpenAI TTS Notebook
- Extracts text from PDFs.
- Splits long PDFs into chunks (~50,000 characters).
- Generates speech using OpenAI TTS.
- Saves audio as MP3 files.

Dependencies:
- openai
- pypdf
- python-dotenv

Environment Variables:
OPENAI_API_KEY=your_api_key_here

Output:
- speech.mp3

Model:
- gpt-4o-mini-tts

Voice:
- fable

Document Chunking
-----------------
Large PDFs are automatically divided into smaller sections for processing and speech generation.

Example:
books['book_1']
books['book_2']
books['book_3']

Suggested .gitignore
--------------------
.env
.ipynb_checkpoints/
__pycache__/
*.pyc

Future Improvements
-------------------
- Automatic chapter detection
- Batch processing of multiple PDFs
- Audio file merging
- Metadata generation
- Additional voice selection
- EPUB and DOCX support

Disclaimer
----------
This project is intended for research, accessibility, and personal audiobook generation from documents you are authorized to use.
