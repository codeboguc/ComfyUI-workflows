# ComfyUI — workflowy

Zbiór wyeksportowanych workflowów ComfyUI (JSON): Trellis 2 / mesh, multiview, Qwen Image oraz upscale. Repozytorium służy do wersjonowania i udostępniania gotowych grafów oraz próbek obrazów — **nie zawiera wag modeli** (checkpointy / diffusion pobierasz osobno).

## Skąd są workflowy

| Źródło | Opis |
|--------|------|
| **PixelArtistry** | Większość plików z prefiksem `PixelArtistry_` oraz część `Trellis2_*` — grafy powiązane ze społecznością PixelArtistry (w samych workflowach często jest link do Discorda: [pixel-artistry.com/discord](https://pixel-artistry.com/discord)). Node’y **Trellis2** pochodzą z repozytorium [visualbruno/ComfyUI-Trellis2](https://github.com/visualbruno/ComfyUI-Trellis2). |
| **testowy.json / testowy.txt** | Eksport testowy oparty o fork **ComfyUI-TRELLIS2** ([PozzettiAndrea/ComfyUI-TRELLIS2](https://github.com/PozzettiAndrea/ComfyUI-TRELLIS2)). To **inna gałąź ekosystemu** niż `visualbruno/ComfyUI-Trellis2` — przed uruchomieniem zainstaluj dokładnie ten custom node, którego oczekują node’y w pliku (porównaj typy node’ów w edytorze). Plik `.txt` jest zapisem JSON (jak `.json`). |
| **image_qwen_*** | Workflowy edycji / multiview pod modele **Qwen Image** — opierają się głównie na wbudowanych node’ach ComfyUI (`comfy-core`). Wymagane modele dobierz przez **ComfyUI Manager** lub wg oficjalnej dokumentacji ComfyUI. |
| **PixelArtistry_UpscaleWorkflow.json** | Upscale — dodatkowe paczki z rejestru Managera, m.in. **ComfyUI_InvSR**, **rgthree-comfy** (wg metadanych w grafie). |

Niektóre grafy (np. multiview, UltraShape) mogą wymagać dodatkowych paczek: **comfyui-kjnodes**, **comfyui-geometrypack**, **comfyui_memory_cleanup**, **ComfyUI-UltraShape**, **ComfyUI-RMBG** itd. — dokładną listę najłatwiej sprawdzić po załadowaniu workflow w ComfyUI (Manager zwykle podpowie brakujące custom nodes).

## Obrazy testowe

W katalogu **`test_images/`** leżą przykładowe **PNG / WebP** z testów (wygenerowane podglądy ComfyUI, concept image, małe assety typu `example.png`). Możesz je skopiować do **`ComfyUI/input/`** albo wskazać ścieżkę bezpośrednio po imporcie workflow.

**Uwaga:** jeśli workflow zapisuje ścieżki bezwzględne z Twojego komputera, po pobraniu repo i tak trzeba ponownie wybrać plik w node **Load Image**.

**Zalecenia przy testach:**

1. Umieść wybrane pliki w **`ComfyUI/input/`**, żeby pokazywały się na liście w UI.
2. Dla workflowów 3D / Trellis użyj **czytelnego renderu** lub zestawu widoków — zależnie od grafu (single image vs multiview).

## Krótka instalacja ComfyUI

1. Zainstaluj **Pythona** (typowo 3.10–3.12) oraz **Git**.
2. Sklonuj oficjalne repozytorium: [comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI).
3. Utwórz wirtualne środowisko w folderze ComfyUI i zainstaluj zależności:
   - `python -m venv .venv`
   - aktywacja venv (Windows: `.venv\Scripts\activate`)
   - `pip install -r requirements.txt`
4. Uruchom interfejs: `python main.py`  
   - Opcjonalnie dla dostępu z sieci LAN: `python main.py --listen 0.0.0.0`
5. **Custom nodes**: zalecany jest [ComfyUI-Manager](https://github.com/ltdrdata/ComfyUI-Manager) — instalacja paczek jednym kliknięciem po imporcie workflow.
6. **Modele** (checkpointy, diffusion, Trellis itd.) pobierz osobno do podfolderów w `ComfyUI/models/` zgodnie z dokumentacją używanych node’ów.

## Jak wczytać workflow

- Przeciągnij plik **`.json`** na canvas w ComfyUI lub użyj opcji wczytania grafu z menu — UI sam zbuduje node’y.

## Pliki w repozytorium

- **Trellis 2 / PixelArtistry**: m.in. `PixelArtistry_Trellis2*.json`, `PixelArtistry_MV_Texture.json`, `Trellis2_MeshRefiner.json`, `Trellis2_MV_*.json`
- **Qwen Image**: `PixelArtistry_image_qwen_image.json`, `image_qwen_image_edit_*.json`
- **Upscale**: `PixelArtistry_UpscaleWorkflow.json`
- **Test**: `testowy.json`, `testowy.txt`

---

Licencje oryginalnych workflowów i modeli należą do ich autorów; to repozytorium przechowuje wyłącznie eksporty JSON oraz małe obrazy testowe na własny użytek i backup.
