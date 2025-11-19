# happy_gpt2 - Activation Steering with GPT-2

This project demonstrates **Activation Steering** to steer the output of **GPT-2 Small** towards "happiness".

## How it Works

1.  **Data Generation**: Uses **Gemini Flash Latest** to generate a dataset of "Happy" and "Sad" sentences.
2.  **Vector Calculation**: Runs these sentences through GPT-2, captures the internal activations at Layer 6, and calculates a "Steering Vector" (`Happy_Mean - Sad_Mean`).
3.  **Steering**: Injects this vector into the model during generation to steer neutral prompts towards happy outputs.
4.  **Evaluation**: Uses **Qwen 3 235B** to rate the happiness of the generated text.

## Setup

1.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```
2.  Set up your `.env` file with API keys:
    ```
    GEMINI_API_KEY=...
    CEREBRAS_API_KEY=...
    ```
3.  Run the notebook `steer.ipynb`.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
