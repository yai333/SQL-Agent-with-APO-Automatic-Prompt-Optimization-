# SQL Agent with APO (Automatic Prompt Optimization)

SQL Agent using Agent-Lightning's APO to optimize prompts with GPT-5. Follows the exact pattern from `agent-lightning/examples/apo/`.

## Setup

### 1. Install Dependencies

```bash
uv sync
```

### 2. Download Spider Dataset

```bash
# Run the setup script
./setup_data.sh
```

Expected structure:
```
data/
  dev.json
  train_spider.json
  tables.json
databases/
  concert_singer/concert_singer.sqlite
  pets_1/pets_1.sqlite
  ...
```

### 3. Set Environment Variables

```bash
export OPENAI_API_KEY="your-api-key"
```

## Usage

### Train with APO

```bash
uv run python train.py
```

This will:
1. Load Spider dev.json and split into train/val
2. Run APO to optimize the SQL generation prompt
3. Save logs to `apo.log`

### Configuration

Edit `train.py` to adjust APO parameters (following `room_selector_apo.py` pattern):

```python
algo = APO[Dict[str, Any]](
    openai_client,
    val_batch_size=10,       # Validation batch size
    gradient_batch_size=4,   # Gradient batch size
    beam_width=2,            # Number of prompts in beam
    branch_factor=2,         # Variants per prompt
    beam_rounds=2,           # Optimization rounds
)
```
