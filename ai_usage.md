# AI Usage

- **Tool/model & version:** Claude Opus 5.5 (Anthropic); ChatGPT-6 in work mode (OpenAI).

- **What I asked for:**
  - *Claude:* refining the project design, proposal outline, and revision after instructor feedback (band ratio + logistic regression as the core, blinded repeat measurements, one optional extension); iNaturalist data-pull guidance and the retrieval script (`inat_pull.py`); the blinding script (`blind.py`); the duplicate/leakage check; the Colab notebook; Fiji measurement protocol and troubleshooting (Colab, Google Drive, Fiji, GitHub); the analysis script (`analyze_final.py`) and figures; drafting an outline for the draft and final reports, README.md, environment.yml, and the presentation slides and speaker notes; APA formatting of citations from sources I supplied.
  - *ChatGPT:* editing the proposal and reports for clarity, organization, and grammar.

- **Snippet of prompt(s):** e.g., "How can I pull a large dataset of research-grade observations from iNaturalist?"; "Can the code be modified to pull only from a single region?"; "Ensure no duplicate individuals across test and measurement sets"; "Doublecheck that my draft is in line with the professor's requirements." Prompts were often accompanied by screenshots of errors or outputs.

- **What I changed before committing:** I chose the study region (Trans-Pecos, iNat place_id 79259) and data-pull parameters; screened and sorted all photos and assigned the test set using head characters; made all band measurements in Fiji (two blinded rounds); decided all exclusions; applied suggested code fixes (e.g., license-code case, folder naming) and ran everything in Colab; and rewrote AI-drafted text in my own words. The optional multimodal LLM comparison was not carried out and is listed as future work.

- **How I verified correctness:** Scripts were run in Colab and tested on dummy files before use; outputs were checked against the data (species and photo counts, coordinates within the study region, photos matching their iNat observations, folder counts of 75/75/25/25, a zero-duplicate check, the expected number of measurement rows per image, light/dark band order using Fiji brightness values, and consistency of the Round 2 key with Round 1). Test-set identifications were confirmed independently of tail banding. The analysis was re-run in my own Colab notebook and reproduced the reported statistics. All citations were checked against the original sources (field guides and papers in hand).
