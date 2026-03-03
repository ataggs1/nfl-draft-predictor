# Browns Draft Predictor

A web app that tracks live NFL Draft picks and uses Claude AI to predict the Cleveland Browns' top 3-5 most likely targets at their next pick.

## Setup

**1. Install dependencies**
```bash
npm install
```

**2. Add your Anthropic API key**

Create a `.env.local` file in the project root:
```
ANTHROPIC_API_KEY=your_api_key_here
```
Get your key at [console.anthropic.com](https://console.anthropic.com/).

> **Note:** `.env.local` is gitignored and will never be committed. You need to create this file manually on every computer you use. It will not sync through GitHub.

**3. Run the app**
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000).

## Using it on draft day

1. As picks are announced, enter them in the **Enter Pick** form (team, player, position, college, round/pick number)
2. Click **Add Pick** — it appears on the draft board
3. Click **Predict First Pick** / **Update Prediction** — Claude analyzes the board and returns the Browns' top 3-5 most likely targets with ranked reasoning
4. Mistyped a pick? Click **Undo last pick**

State lives in memory — refresh the page to reset the board.

## Setting up on a new computer

```bash
git clone https://github.com/YOUR_USERNAME/nfl-draft-predictor.git
cd nfl-draft-predictor
npm install
```

Then create `.env.local` with your API key (see Setup above).

## Updating before each draft

Edit `data/brownsContext.ts` each offseason to update:

| Section | What to update |
|---|---|
| `BROWNS_DRAFT_PICKS` | Pick inventory after trades |
| `BROWNS_ROSTER` | Current depth chart by position |
| `POSITIONAL_NEEDS` | Needs after free agency |
| `CAP_SITUATION` | Current cap space |
| `PROSPECT_BIG_BOARD` | Top prospects from ESPN/PFF/NFL.com |
