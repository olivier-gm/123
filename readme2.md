# Prompts para Gemini: migrar el repositorio a v6 exactamente

**Lo más seguro**: si puedes mover archivos entre máquinas (Drive, USB, correo), copia la carpeta
`auditoria-vial-innova2026` de v6 tal cual y haz commit. Un modelo que reescribe 2.000 líneas a mano
puede equivocarse. Usa estos prompts solo si lo único que puedes pasar a la otra máquina es texto.

**Cómo usarlos**
1. Abre una conversación nueva con Gemini en la máquina de la competencia, con el repo v5 adjunto o accesible.
2. Pega los prompts **en orden** (1 → 9) y en la misma conversación. Espera la respuesta de cada uno antes de pegar el siguiente.
3. Copia cada prompt completo: el bloque de instrucciones y todos los archivos de su sección.
4. El prompt 9 comprueba con huellas SHA-256 que cada archivo quedó idéntico. No hagas commit hasta que diga `TODO EXACTO`.

---

## Prompt 1: Contexto y reglas

````text
PROMPT 1 de 9. Vas a actualizar mi repositorio "auditoria-vial-innova2026" (reto de video del
Hackatón Venezuela INNOVA 2026, rama "desarrollo") de la versión v5 a la v6. En los prompts 2 a 8
te paso los archivos completos de v6. En el 9 verificamos.

REGLAS ESTRICTAS (léelas dos veces):
1. Copia cada archivo EXACTAMENTE como te lo doy: mismo contenido, misma ruta, mismo nombre.
   No corrijas, no "mejores", no reformatees, no traduzcas, no agregues ni quites comentarios,
   no cambies ningún número. Si crees que hay un error, dímelo, pero NO lo cambies.
2. Borra estos archivos obsoletos de v5: src/checkpoint.py, src/renderer.py, PLAN_DE_DESARROLLO.md.
3. NO toques estos archivos (siguen igual que en v5): src/validator.py, src/openrouter_client.py,
   src/decision_optimizer.py, .gitignore, .gitlab-ci.yml.
4. Nunca crees ni subas un archivo .env con claves. Las claves van en Colab Secrets.
5. Si me entregas el repositorio como ZIP, la carpeta raíz dentro del ZIP debe llamarse
   "auditoria-vial-innova2026/" (el notebook lo descomprime en /content).

Contexto (para que entiendas, no para que cambies nada):
- v5 bajó de 4,79 a 4,17 puntos porque la geometría estaba mal. Asumía flujo vehicular de derecha a
  izquierda con una línea de detención casi vertical, pero en el video los vehículos vienen del
  fondo hacia la cámara y cruzan la línea de detención hacia abajo. Por eso perdía giros y carros:
  contó 12 cuando la v4 contaba 28.
- v6 tiene 3 etapas:
  (1) YOLO11m + ByteTrack vuelca las pistas a tracks.jsonl en Drive y se puede reanudar si Colab se corta.
  (2) Conteo offline con las reglas de la sección 3: polilínea de detención medida, compuerta
      peatonal central, semáforo de dos cabezales y unión de IDs fragmentados.
  (3) Render de video_auditado.mp4 a 960x544 con ffmpeg.
- Se puede recontar sin volver a correr YOLO (--solo-conteo) y comparar interpretaciones
  (tools/variantes.py).

Responde solo: "Listo para recibir los archivos de v6" y espera el prompt 2.
````


## Prompt 2: Configuracion y dependencias

Copia desde aqui hasta el final de esta seccion:

````text
PROMPT 2 de 9. Crea o reemplaza estos archivos con el contenido EXACTO de cada bloque (sin cambiar ni un caracter). Cuando termines, responde solo con la lista de rutas creadas y espera el siguiente prompt.
````

### Archivo: `config/interseccion_default.json`

````json
{
  "version": "v6",
  "metadata": {
    "descripcion": "Av. Universidad / Farmacia SAAS (1920x1088). Geometria medida sobre el video de practica. Los vehiculos vienen del fondo (arriba-derecha) hacia la camara y cruzan la linea de detencion hacia ABAJO (y crece). Los peatones cruzan de izquierda a derecha (o al reves) sobre el rayado. Cabezal DERECHO del semaforo = semaforo peatonal que manda.",
    "resolucion_referencia": [1920, 1088],
    "unidades_coordenadas": "normalizadas_0_a_1"
  },
  "zonas": {
    "linea_detencion_polilinea": [
      [0.29, 0.700], [0.50, 0.719], [0.70, 0.730], [0.76, 0.735], [0.94, 0.744], [1.00, 0.748]
    ],
    "rayado_borde_superior": [
      [0.090, 0.708], [0.280, 0.721], [0.344, 0.726], [0.417, 0.731], [0.495, 0.737],
      [0.651, 0.749], [0.724, 0.758], [0.792, 0.767], [0.896, 0.790]
    ],
    "rayado_borde_inferior": [
      [0.013, 0.746], [0.094, 0.756], [0.177, 0.765], [0.250, 0.772], [0.333, 0.779],
      [0.411, 0.788], [0.531, 0.800], [0.604, 0.809], [0.703, 0.823], [0.833, 0.832]
    ],
    "zona_peatonal_poligono": [
      [0.00, 0.665], [0.30, 0.672], [0.50, 0.675], [0.75, 0.690], [1.00, 0.700],
      [1.00, 0.900], [0.50, 0.875], [0.00, 0.860]
    ],
    "semaforo_busqueda_roi": [0.075, 0.225, 0.160, 0.345],
    "semaforo_cabezal_izquierdo": [0.0875, 0.241, 0.1104, 0.327],
    "semaforo_cabezal_derecho": [0.1208, 0.241, 0.1438, 0.327]
  },
  "tracking": {
    "modelo_yolo": "yolo11m.pt",
    "tracker_config": "config/bytetrack_v6.yaml",
    "conf_threshold": 0.10,
    "iou_threshold": 0.50,
    "imgsz": 1280,
    "frame_stride": 2,
    "half": true,
    "device": null,
    "flush_cada_frames": 300
  },
  "semaforo": {
    "hsv_rojo_s_min": 70,
    "hsv_rojo_v_min": 130,
    "hsv_verde_s_min": 60,
    "hsv_verde_v_min": 140,
    "min_pixeles": 12,
    "separacion_min_centroides_px": 12,
    "peso_cabezal_izquierdo": 0.6,
    "umbral_confianza": 0.62,
    "min_segmento_s": 2.5,
    "estado_inicial_por_defecto": "rojo"
  },
  "conteo": {
    "vehiculos": {
      "margen_aguas_arriba": 0.004,
      "margen_aguas_abajo": 0.035,
      "max_frac_regreso": 0.2,
      "min_detecciones": 3,
      "x_min_cruce": 0.26,
      "x_max_cruce": 1.0,
      "umbral_bus": 0.2,
      "umbral_ambiguedad_clase": 0.25,
      "camion_como": "carro",
      "peso_voto_moto": 3.0,
      "rescate_moto_inicio_en_linea": true,
      "rescate_max_d_inicio": 0.06,
      "rescate_min_d_max": 0.15,
      "usar_decision_model_clase": true,
      "dedup_ventana_s": 0.8,
      "dedup_iou_4ruedas": 0.5,
      "dedup_iou_moto": 0.7
    },
    "peatones": {
      "compuerta_x": 0.50,
      "compuerta_margen_x": 0.02,
      "min_span_x": 0.08,
      "min_detecciones": 5,
      "margen_rayado_rel": 0.03,
      "ventana_rayado_x": 0.12,
      "lookback_semaforo_s": 3.0,
      "vel_max_rel_s": 0.35,
      "frac_max_solape_moto": 0.4,
      "ignorar_cortados_borde_inferior": true,
      "borde_inferior_rel": 0.985,
      "excluir_primer_plano": true
    },
    "stitching": {
      "habilitado": true,
      "gap_max_s_4ruedas": 1.2,
      "dist_max_rel_4ruedas": 0.06,
      "gap_max_s_moto": 0.8,
      "dist_max_rel_moto": 0.03,
      "gap_max_s_peaton": 1.0,
      "dist_max_rel_peaton": 0.04
    },
    "incluir_camiones_legales_en_csv": false
  },
  "render": {
    "ancho": 960,
    "alto": 544,
    "crf": 28,
    "preset": "veryfast"
  },
  "openrouter": {
    "habilitado": true,
    "decision_model": "microsoft/microsoft-decision-1.1",
    "fallback_vlm_model": "openai/gpt-6-luna",
    "usar_fallback_vlm_en_zona_gris": false,
    "umbral_aceptar_infraccion": 0.65,
    "umbral_rechazar_infraccion": 0.35,
    "umbral_confianza_yolo_sin_api": 0.72,
    "max_llamadas_api_por_video": 120,
    "timeout_segundos": 15,
    "max_reintentos": 2
  }
}
````

### Archivo: `config/bytetrack_v6.yaml`

````yaml
# ByteTrack afinado para v6: camara fija, enjambres de motos y grupos de peatones.
# Ultralytics lee este archivo con model.track(tracker="config/bytetrack_v6.yaml").
tracker_type: bytetrack
track_high_thresh: 0.25   # umbral de la primera asociacion
track_low_thresh: 0.1     # umbral de la segunda asociacion (detecciones debiles)
new_track_thresh: 0.3     # confianza minima para crear una pista nueva
track_buffer: 60          # frames que una pista perdida sigue viva (con stride 2 = 4 s reales a 30 fps)
match_thresh: 0.8         # umbral de matching
fuse_score: True          # fusionar confianza e IoU en el matching
````

### Archivo: `requirements.txt`

````text
# Dependencias v6 (Google Colab con GPU T4/L4). ffmpeg ya viene instalado en Colab.
ultralytics==8.4.220
opencv-python-headless>=4.10.0
numpy>=1.26.0
requests>=2.32.0
python-dotenv>=1.0.1
lap>=0.5.12
pytest>=8.0.0
````

### Archivo: `.env.example`

````text
# Plantilla de variables de entorno. Copiala a .env (que NUNCA se sube) y completa tu clave.
# En Colab es mejor usar Secrets (icono de llave) en lugar de .env.

# --- OpenRouter (opcional: solo desambigua carro/autobus/camion dudosos) ---
OPENROUTER_API_KEY=
OPENROUTER_ENABLED=true
OPENROUTER_APP_TITLE=Auditoria-Vial-INNOVA-2026
OPENROUTER_HTTP_REFERER=https://gitlab.com/hackathon-ia
OPENROUTER_DECISION_MODEL=microsoft/microsoft-decision-1.1
OPENROUTER_FALLBACK_VLM_MODEL=openai/gpt-6-luna
OPENROUTER_USE_VLM_FALLBACK=false
OPENROUTER_MAX_CALLS=120
OPENROUTER_TIMEOUT_SECONDS=15
OPENROUTER_MAX_RETRIES=2

# --- Vision local ---
YOLO_MODEL=yolo11m.pt
TRACKER_CONFIG=config/bytetrack_v6.yaml

# --- Metadatos para salida.json (grupo/subgrupo/proyecto) ---
GITLAB_REPO=
````

### Archivo: `src/__init__.py`

````python
"""Sistema Autonomo de Auditoria Vial e Infracciones - Hackaton Venezuela INNOVA 2026."""

__version__ = "6.0.0"
````

### Archivo: `tools/__init__.py`

(archivo vacio: crealo sin contenido)

### Archivo: `tests/__init__.py`

(archivo vacio: crealo sin contenido)

## Prompt 3: Carga de configuracion, geometria, semaforo y tracker

Copia desde aqui hasta el final de esta seccion:

````text
PROMPT 3 de 9. Crea o reemplaza estos archivos con el contenido EXACTO de cada bloque (sin cambiar ni un caracter). Cuando termines, responde solo con la lista de rutas creadas y espera el siguiente prompt.
````

### Archivo: `src/config_loader.py`

````python
"""Carga de configuracion (JSON + .env) y construccion de la geometria de escena v6."""

from __future__ import annotations

import copy
import json
import os
from dataclasses import dataclass
from pathlib import Path
from typing import Any, Dict, List, Optional, Sequence, Tuple

import numpy as np

REPO_ROOT = Path(__file__).resolve().parents[1]
REQUIRED_SECTIONS = ("zonas", "tracking", "semaforo", "conteo", "openrouter")


@dataclass
class SceneGeometry:
    """Zonas de la escena escaladas a pixeles del video real."""

    width: int
    height: int
    linea_detencion: np.ndarray  # (N, 2) px, ordenada por x creciente
    rayado: np.ndarray  # poligono (M, 2) px
    zona_peatonal: np.ndarray  # poligono (K, 2) px
    semaforo_roi: Tuple[int, int, int, int]  # x1, y1, x2, y2 px
    semaforo_split_x: float  # px: frontera entre cabezal izquierdo y derecho
    compuerta_x: float  # px: compuerta vertical de conteo peatonal
    compuerta_margen: float  # px: histeresis a cada lado de la compuerta


def resolve_repo_path(path_str: str) -> str:
    """Resuelve rutas relativas al repositorio (ej. config/bytetrack_v6.yaml); deja intactos nombres internos."""
    if not path_str:
        return path_str
    p = Path(path_str)
    if p.is_absolute() and p.exists():
        return str(p)
    candidate = REPO_ROOT / p
    if candidate.exists():
        return str(candidate)
    return path_str


def load_env_file(env_path: Optional[str | Path] = None) -> None:
    """Carga variables desde .env sin sobreescribir las ya definidas en el entorno."""
    candidates = [Path(env_path)] if env_path else [Path.cwd() / ".env", REPO_ROOT / ".env"]
    target = next((p for p in candidates if p.exists() and p.is_file()), None)
    if target is None:
        return
    try:
        from dotenv import load_dotenv

        load_dotenv(dotenv_path=target, override=False)
        return
    except ImportError:
        pass
    for raw_line in target.read_text(encoding="utf-8").splitlines():
        line = raw_line.strip()
        if not line or line.startswith("#") or "=" not in line:
            continue
        key, value = line.split("=", 1)
        key = key.strip()
        value = value.strip().strip('"').strip("'")
        if key and key not in os.environ:
            os.environ[key] = value


def _env_bool(name: str, default: bool) -> bool:
    raw = os.getenv(name)
    if raw is None or raw.strip() == "":
        return default
    return raw.strip().lower() in ("1", "true", "yes", "si", "on")


def apply_env_overrides(cfg: Dict[str, Any]) -> Dict[str, Any]:
    """Aplica overrides desde variables de entorno sobre la configuracion JSON."""
    or_cfg = cfg.setdefault("openrouter", {})
    tr_cfg = cfg.setdefault("tracking", {})

    if os.getenv("OPENROUTER_ENABLED"):
        or_cfg["habilitado"] = _env_bool("OPENROUTER_ENABLED", bool(or_cfg.get("habilitado", True)))
    if os.getenv("OPENROUTER_DECISION_MODEL"):
        or_cfg["decision_model"] = os.environ["OPENROUTER_DECISION_MODEL"].strip()
    if os.getenv("OPENROUTER_FALLBACK_VLM_MODEL"):
        or_cfg["fallback_vlm_model"] = os.environ["OPENROUTER_FALLBACK_VLM_MODEL"].strip()
    if os.getenv("OPENROUTER_USE_VLM_FALLBACK"):
        or_cfg["usar_fallback_vlm_en_zona_gris"] = _env_bool(
            "OPENROUTER_USE_VLM_FALLBACK", bool(or_cfg.get("usar_fallback_vlm_en_zona_gris", False))
        )
    if os.getenv("OPENROUTER_MAX_CALLS"):
        or_cfg["max_llamadas_api_por_video"] = int(os.environ["OPENROUTER_MAX_CALLS"])
    if os.getenv("OPENROUTER_TIMEOUT_SECONDS"):
        or_cfg["timeout_segundos"] = int(os.environ["OPENROUTER_TIMEOUT_SECONDS"])
    if os.getenv("OPENROUTER_MAX_RETRIES"):
        or_cfg["max_reintentos"] = int(os.environ["OPENROUTER_MAX_RETRIES"])
    if os.getenv("YOLO_MODEL"):
        tr_cfg["modelo_yolo"] = os.environ["YOLO_MODEL"].strip()
    if os.getenv("TRACKER_CONFIG"):
        tr_cfg["tracker_config"] = os.environ["TRACKER_CONFIG"].strip()
    return cfg


def load_config(config_path: str | Path, env_path: Optional[str | Path] = None) -> Dict[str, Any]:
    """Lee el JSON de configuracion, carga .env y valida las secciones minimas."""
    load_env_file(env_path)
    path = Path(config_path)
    if not path.exists():
        raise FileNotFoundError(f"No se encontro el archivo de configuracion: {path}")
    with path.open("r", encoding="utf-8") as fh:
        cfg = json.load(fh)
    for req in REQUIRED_SECTIONS:
        if req not in cfg:
            raise ValueError(f"Falta la seccion obligatoria '{req}' en {path}")
    return apply_env_overrides(cfg)


def apply_overrides(cfg: Dict[str, Any], overrides: Dict[str, Any]) -> Dict[str, Any]:
    """Devuelve una copia de cfg con overrides en notacion de puntos, ej. {'conteo.vehiculos.margen_aguas_abajo': 0.02}."""
    out = copy.deepcopy(cfg)
    for dotted, value in overrides.items():
        node = out
        parts = dotted.split(".")
        for key in parts[:-1]:
            node = node.setdefault(key, {})
        node[parts[-1]] = value
    return out


def _to_px(points: Sequence[Sequence[float]], w: int, h: int, normalized: bool) -> np.ndarray:
    arr = np.array(points, dtype=np.float32).reshape(-1, 2)
    if normalized:
        arr[:, 0] *= float(w)
        arr[:, 1] *= float(h)
    return arr


def _roi_px(roi: Sequence[float], w: int, h: int, normalized: bool) -> Tuple[int, int, int, int]:
    if normalized:
        x1 = int(round(roi[0] * w))
        y1 = int(round(roi[1] * h))
        x2 = int(round(roi[2] * w))
        y2 = int(round(roi[3] * h))
    else:
        x1, y1, x2, y2 = [int(round(v)) for v in roi]
    x1 = max(0, min(w - 1, x1))
    y1 = max(0, min(h - 1, y1))
    x2 = max(x1 + 1, min(w, x2))
    y2 = max(y1 + 1, min(h, y2))
    return x1, y1, x2, y2


def build_scene_geometry(cfg: Dict[str, Any], width: int, height: int) -> SceneGeometry:
    """Convierte las coordenadas normalizadas de config a pixeles de la resolucion real del video."""
    meta = cfg.get("metadata", {})
    normalized = meta.get("unidades_coordenadas", "normalizadas_0_a_1") == "normalizadas_0_a_1"
    z = cfg["zonas"]

    linea = _to_px(z["linea_detencion_polilinea"], width, height, normalized)
    if len(linea) < 2:
        raise ValueError("linea_detencion_polilinea necesita al menos 2 puntos")
    linea = linea[np.argsort(linea[:, 0])]

    sup = _to_px(z["rayado_borde_superior"], width, height, normalized)
    inf = _to_px(z["rayado_borde_inferior"], width, height, normalized)
    sup = sup[np.argsort(sup[:, 0])]
    inf = inf[np.argsort(inf[:, 0])]
    rayado = np.concatenate([sup, inf[::-1]], axis=0).astype(np.float32)

    zona = _to_px(z["zona_peatonal_poligono"], width, height, normalized)

    roi = _roi_px(z["semaforo_busqueda_roi"], width, height, normalized)
    left = z.get("semaforo_cabezal_izquierdo")
    right = z.get("semaforo_cabezal_derecho")
    if left and right:
        # Frontera: punto medio entre el borde derecho del cabezal izquierdo y el borde izquierdo del derecho
        split_norm = 0.5 * (float(left[2]) + float(right[0]))
        split_x = split_norm * width if normalized else split_norm
    else:
        split_x = 0.5 * (roi[0] + roi[2])

    peat = cfg.get("conteo", {}).get("peatones", {})
    compuerta_x = float(peat.get("compuerta_x", 0.5)) * width
    compuerta_margen = float(peat.get("compuerta_margen_x", 0.02)) * width

    return SceneGeometry(
        width=int(width),
        height=int(height),
        linea_detencion=linea.astype(np.float32),
        rayado=rayado,
        zona_peatonal=zona.astype(np.float32),
        semaforo_roi=roi,
        semaforo_split_x=float(split_x),
        compuerta_x=compuerta_x,
        compuerta_margen=compuerta_margen,
    )


def describe_config(cfg: Dict[str, Any]) -> List[str]:
    """Resumen corto de parametros clave (para logs)."""
    v = cfg["conteo"]["vehiculos"]
    p = cfg["conteo"]["peatones"]
    t = cfg["tracking"]
    return [
        f"YOLO={t.get('modelo_yolo')} imgsz={t.get('imgsz')} stride={t.get('frame_stride')} tracker={t.get('tracker_config')}",
        f"vehiculos: arriba={v.get('margen_aguas_arriba')} abajo={v.get('margen_aguas_abajo')} camion_como={v.get('camion_como')}",
        f"peatones: compuerta_x={p.get('compuerta_x')} margen_rayado={p.get('margen_rayado_rel')} lookback={p.get('lookback_semaforo_s')}s",
    ]
````

### Archivo: `src/geometry.py`

````python
"""Utilidades geometricas v6: polilinea de detencion, poligonos y solapes de cajas."""

from __future__ import annotations

from typing import Sequence, Tuple

import cv2
import numpy as np

Point = Tuple[float, float]
Box = Tuple[float, float, float, float]


def point_in_polygon(pt: Point, polygon: np.ndarray) -> bool:
    """True si el punto esta dentro o sobre el borde del poligono."""
    res = cv2.pointPolygonTest(polygon.astype(np.float32).reshape(-1, 1, 2), (float(pt[0]), float(pt[1])), False)
    return res >= 0


def polygon_signed_distance(pt: Point, polygon: np.ndarray) -> float:
    """Distancia en pixeles al borde del poligono: positiva dentro, negativa fuera."""
    return float(
        cv2.pointPolygonTest(polygon.astype(np.float32).reshape(-1, 1, 2), (float(pt[0]), float(pt[1])), True)
    )


def polyline_y_at(poly: np.ndarray, x: float) -> float:
    """Altura (y) de la polilinea en la abscisa x. Extrapola linealmente fuera de sus extremos."""
    xs = poly[:, 0]
    ys = poly[:, 1]
    if x <= xs[0]:
        slope = (ys[1] - ys[0]) / max(1e-6, xs[1] - xs[0])
        return float(ys[0] + slope * (x - xs[0]))
    if x >= xs[-1]:
        slope = (ys[-1] - ys[-2]) / max(1e-6, xs[-1] - xs[-2])
        return float(ys[-1] + slope * (x - xs[-1]))
    return float(np.interp(x, xs, ys))


def stopline_signed_distance(pt: Point, poly: np.ndarray, height: int) -> float:
    """Distancia vertical normalizada a la linea de detencion.

    < 0: aguas arriba (antes de la linea, hacia el fondo de la imagen).
    > 0: aguas abajo (la cruzo, hacia la camara).
    """
    return (float(pt[1]) - polyline_y_at(poly, float(pt[0]))) / max(1.0, float(height))


def bbox_iou(a: Box, b: Box) -> float:
    ix = max(0.0, min(a[2], b[2]) - max(a[0], b[0]))
    iy = max(0.0, min(a[3], b[3]) - max(a[1], b[1]))
    inter = ix * iy
    area_a = max(0.0, a[2] - a[0]) * max(0.0, a[3] - a[1])
    area_b = max(0.0, b[2] - b[0]) * max(0.0, b[3] - b[1])
    union = area_a + area_b - inter
    return inter / union if union > 0 else 0.0


def bottom_center(box: Box) -> Point:
    """Punto de apoyo sobre el pavimento (centro del borde inferior de la caja)."""
    return ((box[0] + box[2]) * 0.5, box[3])


def polygon_y_range_at(polygon: np.ndarray, x: float) -> Tuple[float, float]:
    """Rango vertical (ymin, ymax) del poligono en la abscisa x (para dibujar la compuerta)."""
    pts = polygon.reshape(-1, 2)
    ys = []
    n = len(pts)
    for i in range(n):
        x0, y0 = pts[i]
        x1, y1 = pts[(i + 1) % n]
        if (x0 - x) * (x1 - x) <= 0 and x0 != x1:
            t = (x - x0) / (x1 - x0)
            ys.append(y0 + t * (y1 - y0))
    if not ys:
        return float(pts[:, 1].min()), float(pts[:, 1].max())
    return float(min(ys)), float(max(ys))


def scale_points(points: Sequence[Sequence[float]], sx: float, sy: float) -> np.ndarray:
    arr = np.array(points, dtype=np.float32).reshape(-1, 2).copy()
    arr[:, 0] *= sx
    arr[:, 1] *= sy
    return arr
````

### Archivo: `src/traffic_light.py`

````python
"""Semaforo peatonal v6: lectura por frame (dos cabezales) + suavizado temporal offline.

En la escena hay dos cabezales lado a lado. Manda el cabezal DERECHO:
- derecho en verde (figura caminando)  => semaforo peatonal VERDE => luz ROJA para vehiculos.
- derecho en rojo                      => semaforo peatonal ROJO  => vehiculos pueden pasar.
El cabezal izquierdo muestra el color opuesto, asi que se usa como evidencia secundaria.

Regla robusta a pequenos desplazamientos de camara: si se ven ambos colores, se comparan los
centroides; verde a la derecha del rojo => "verde". Si solo se ve un color, se usa la posicion
respecto a la frontera entre cabezales. Si no hay evidencia suficiente => "?" (se mantiene el
estado anterior en la etapa de suavizado).
"""

from __future__ import annotations

import bisect
from dataclasses import dataclass
from typing import Any, Dict, List, Sequence, Tuple

import cv2
import numpy as np

VERDE = "verde"
ROJO = "rojo"
DESCONOCIDO = "?"


@dataclass
class LightRaw:
    label: str  # "verde" | "rojo" | "?"
    conf: float
    px_verde: int
    px_rojo: int


class PedestrianLightReader:
    """Lee el estado crudo del semaforo peatonal en un frame BGR."""

    def __init__(self, roi: Tuple[int, int, int, int], split_x: float, sem_cfg: Dict[str, Any]) -> None:
        self.roi = roi
        self.split_x = float(split_x)
        self.min_px = int(sem_cfg.get("min_pixeles", 12))
        self.umbral = float(sem_cfg.get("umbral_confianza", 0.62))
        self.peso_izq = float(sem_cfg.get("peso_cabezal_izquierdo", 0.6))
        self.min_sep = float(sem_cfg.get("separacion_min_centroides_px", 12))
        s_r = int(sem_cfg.get("hsv_rojo_s_min", 70))
        v_r = int(sem_cfg.get("hsv_rojo_v_min", 130))
        s_g = int(sem_cfg.get("hsv_verde_s_min", 60))
        v_g = int(sem_cfg.get("hsv_verde_v_min", 150))
        self._red_lo1 = np.array([0, s_r, v_r], dtype=np.uint8)
        self._red_hi1 = np.array([10, 255, 255], dtype=np.uint8)
        self._red_lo2 = np.array([165, s_r, v_r], dtype=np.uint8)
        self._red_hi2 = np.array([180, 255, 255], dtype=np.uint8)
        self._green_lo = np.array([40, s_g, v_g], dtype=np.uint8)
        self._green_hi = np.array([95, 255, 255], dtype=np.uint8)

    def crop(self, frame_bgr: np.ndarray) -> np.ndarray:
        x1, y1, x2, y2 = self.roi
        return frame_bgr[y1:y2, x1:x2]

    def masks(self, frame_bgr: np.ndarray) -> Tuple[np.ndarray, np.ndarray]:
        crop = self.crop(frame_bgr)
        if crop.size == 0:
            empty = np.zeros((1, 1), dtype=np.uint8)
            return empty, empty
        hsv = cv2.cvtColor(crop, cv2.COLOR_BGR2HSV)
        mask_r = cv2.bitwise_or(
            cv2.inRange(hsv, self._red_lo1, self._red_hi1),
            cv2.inRange(hsv, self._red_lo2, self._red_hi2),
        )
        mask_g = cv2.inRange(hsv, self._green_lo, self._green_hi)
        return mask_r, mask_g

    def read(self, frame_bgr: np.ndarray) -> LightRaw:
        x1 = self.roi[0]
        mask_r, mask_g = self.masks(frame_bgr)
        _, xs_r = np.nonzero(mask_r)
        _, xs_g = np.nonzero(mask_g)
        n_r = int(xs_r.size)
        n_g = int(xs_g.size)

        # 1) Regla de centroides (ambos cabezales visibles)
        if n_r >= self.min_px and n_g >= self.min_px:
            cx_r = float(xs_r.mean()) + x1
            cx_g = float(xs_g.mean()) + x1
            if cx_g - cx_r >= self.min_sep:
                return LightRaw(VERDE, 0.95, n_g, n_r)
            if cx_r - cx_g >= self.min_sep:
                return LightRaw(ROJO, 0.95, n_g, n_r)

        # 2) Regla por posicion respecto a la frontera entre cabezales
        sx = self.split_x - x1
        g_right = int(np.count_nonzero(xs_g >= sx))
        g_left = n_g - g_right
        r_right = int(np.count_nonzero(xs_r >= sx))
        r_left = n_r - r_right
        score_verde = g_right + self.peso_izq * r_left
        score_rojo = r_right + self.peso_izq * g_left
        total = score_verde + score_rojo
        if total < self.min_px:
            return LightRaw(DESCONOCIDO, 0.0, n_g, n_r)
        if score_verde >= score_rojo:
            label, conf = VERDE, score_verde / total
        else:
            label, conf = ROJO, score_rojo / total
        if conf < self.umbral:
            return LightRaw(DESCONOCIDO, float(conf), n_g, n_r)
        return LightRaw(label, float(conf), n_g, n_r)


def smooth_light_labels(
    times: Sequence[float],
    labels: Sequence[str],
    min_segment_s: float = 2.5,
    default: str = ROJO,
) -> List[str]:
    """Suaviza la serie cruda: mantiene el ultimo estado ante '?' y elimina parpadeos cortos."""
    n = len(labels)
    if n == 0:
        return []
    out = [lab if lab in (VERDE, ROJO) else DESCONOCIDO for lab in labels]
    first_known = next((lab for lab in out if lab != DESCONOCIDO), default)
    prev = first_known
    for i in range(n):
        if out[i] == DESCONOCIDO:
            out[i] = prev
        else:
            prev = out[i]
    if n == 1:
        return out

    diffs = [times[i + 1] - times[i] for i in range(n - 1) if times[i + 1] > times[i]]
    dt = float(np.median(diffs)) if diffs else 0.0

    runs: List[List[Any]] = []  # [label, start_idx, end_idx]
    for i, lab in enumerate(out):
        if runs and runs[-1][0] == lab:
            runs[-1][2] = i
        else:
            runs.append([lab, i, i])

    def dur(run: List[Any]) -> float:
        return float(times[run[2]] - times[run[1]]) + dt

    while len(runs) > 1:
        idx = min(range(len(runs)), key=lambda k: dur(runs[k]))
        if dur(runs[idx]) >= min_segment_s:
            break
        if idx == 0:
            runs[1][1] = runs[0][1]
            runs.pop(0)
            continue
        runs[idx - 1][2] = runs[idx][2]
        runs.pop(idx)
        if idx < len(runs) and runs[idx][0] == runs[idx - 1][0]:
            runs[idx - 1][2] = runs[idx][2]
            runs.pop(idx)

    for lab, s, e in runs:
        for i in range(s, e + 1):
            out[i] = lab
    return out


class LightTimeline:
    """Estado suavizado del semaforo peatonal consultable por tiempo (segundos)."""

    def __init__(self, times: Sequence[float], labels: Sequence[str]) -> None:
        self.times = [float(t) for t in times]
        self.labels = list(labels)

    def at(self, t: float) -> str:
        if not self.times:
            return ROJO
        i = bisect.bisect_right(self.times, float(t)) - 1
        i = max(0, min(i, len(self.labels) - 1))
        return self.labels[i]

    def runs(self) -> List[Tuple[float, float, str]]:
        """Fases [(inicio_s, fin_s, estado)] para el resumen ejecutivo y la depuracion."""
        out: List[Tuple[float, float, str]] = []
        for t, lab in zip(self.times, self.labels):
            if out and out[-1][2] == lab:
                out[-1] = (out[-1][0], t, lab)
            else:
                out.append((t, t, lab))
        return [(round(a, 2), round(b, 2), lab) for a, b, lab in out]
````

### Archivo: `src/tracker.py`

````python
"""Deteccion + seguimiento multiobjeto (Ultralytics YOLO + ByteTrack/BoT-SORT)."""

from __future__ import annotations

from dataclasses import dataclass
from typing import Dict, List, Optional, Protocol, Tuple

import numpy as np

# Mapeo COCO -> categorias del reto. La bicicleta solo sirve para descartar ciclistas como peatones.
COCO_TO_VIAL: Dict[int, str] = {
    0: "peaton",
    1: "bicicleta",
    2: "carro",
    3: "moto",
    5: "autobus",
    7: "camion",
}


@dataclass
class Detection:
    """Deteccion rastreada en un fotograma."""

    track_id: int
    categoria: str
    conf: float
    bbox: Tuple[float, float, float, float]  # x1, y1, x2, y2

    @property
    def bottom_center(self) -> Tuple[float, float]:
        x1, _, x2, y2 = self.bbox
        return ((x1 + x2) * 0.5, y2)


class DetectorTrackerProtocol(Protocol):
    """Interfaz comun: tracker real en GPU o tracker sintetico de pruebas."""

    def track_frame(self, frame_bgr: np.ndarray, frame_idx: int) -> List[Detection]:
        ...


class UltralyticsYOLOTracker:
    """YOLO11 + tracker de Ultralytics con persistencia de IDs entre frames."""

    def __init__(
        self,
        model_name: str = "yolo11m.pt",
        tracker_config: str = "bytetrack.yaml",
        conf_threshold: float = 0.10,
        iou_threshold: float = 0.50,
        imgsz: int = 1280,
        half: bool = True,
        device: Optional[str] = None,
    ) -> None:
        try:
            from ultralytics import YOLO
        except ImportError as exc:
            raise ImportError("ultralytics no esta instalado: pip install -r requirements.txt") from exc
        import logging

        # Ultralytics 8.4 imprime un aviso por frame (p. ej. 'half' obsoleto): miles de lineas en Colab.
        logging.getLogger("ultralytics").setLevel(logging.ERROR)

        self.model = YOLO(model_name)
        self.tracker_config = tracker_config
        self.conf_threshold = conf_threshold
        self.iou_threshold = iou_threshold
        self.imgsz = imgsz
        self.device = device
        self.target_classes = list(COCO_TO_VIAL.keys())
        try:
            import torch

            self.half = bool(half) and torch.cuda.is_available()
        except Exception:
            self.half = False

    def track_frame(self, frame_bgr: np.ndarray, frame_idx: int) -> List[Detection]:
        kwargs = dict(
            source=frame_bgr,
            persist=True,
            tracker=self.tracker_config,
            conf=self.conf_threshold,
            iou=self.iou_threshold,
            imgsz=self.imgsz,
            classes=self.target_classes,
            half=self.half,
            verbose=False,
        )
        if self.device not in (None, ""):
            kwargs["device"] = self.device
        results = self.model.track(**kwargs)
        detections: List[Detection] = []
        if not results:
            return detections
        res = results[0]
        if res.boxes is None or res.boxes.id is None:
            return detections

        boxes_xyxy = res.boxes.xyxy.cpu().numpy()
        track_ids = res.boxes.id.int().cpu().tolist()
        classes = res.boxes.cls.int().cpu().tolist()
        confs = res.boxes.conf.cpu().tolist()
        for xyxy, tid, cls_id, conf in zip(boxes_xyxy, track_ids, classes, confs):
            cat = COCO_TO_VIAL.get(int(cls_id))
            if cat is None:
                continue
            detections.append(
                Detection(
                    track_id=int(tid),
                    categoria=cat,
                    conf=float(conf),
                    bbox=(float(xyxy[0]), float(xyxy[1]), float(xyxy[2]), float(xyxy[3])),
                )
            )
        return detections
````

## Prompt 4: Entregables y etapa 1 (tracking reanudable)

Copia desde aqui hasta el final de esta seccion:

````text
PROMPT 4 de 9. Crea o reemplaza estos archivos con el contenido EXACTO de cada bloque (sin cambiar ni un caracter). Cuando termines, responde solo con la lista de rutas creadas y espera el siguiente prompt.
````

### Archivo: `src/outputs.py`

````python
"""Escritura de entregables: reporte_vial.csv, salida.json y resumen_ejecutivo.json."""

from __future__ import annotations

import csv
import json
import os
import subprocess
from datetime import datetime, timedelta, timezone
from pathlib import Path
from typing import Any, Dict, List, Optional, Tuple
from urllib.parse import urlparse

from src.validator import EXPECTED_CSV_COLUMNS

VET_TZ = timezone(timedelta(hours=-4))
CUENTAS_KEYS = ("carros", "motos", "autobuses", "personas", "infracciones")


def now_vet_iso() -> str:
    """Fecha y hora actual ISO-8601 con zona horaria de Venezuela (-04:00)."""
    return datetime.now(VET_TZ).isoformat(timespec="seconds")


def format_mmss(seconds: float) -> str:
    total = max(0, int(round(seconds)))
    mins, secs = divmod(total, 60)
    return f"{mins:02d}:{secs:02d}"


def parse_gitlab_repo_path(url: str) -> str:
    """Extrae la ruta completa (con subgrupos) de una URL HTTPS o SSH de GitLab."""
    cleaned = url.strip().rstrip("/")
    if cleaned.endswith(".git"):
        cleaned = cleaned[:-4]
    if "://" in cleaned:
        return urlparse(cleaned).path.strip("/")
    if ":" in cleaned:
        return cleaned.split(":", 1)[1].strip("/")
    return cleaned.strip("/")


def detect_git_metadata(default_repo: str = "hackathon-ia/participante-000") -> Tuple[str, str]:
    """Repositorio (con subgrupos) y hash del commit actual."""
    repo = default_repo
    commit = "0" * 40
    try:
        url = subprocess.check_output(["git", "remote", "get-url", "origin"], text=True, stderr=subprocess.DEVNULL).strip()
        parsed = parse_gitlab_repo_path(url)
        if parsed:
            repo = parsed
    except Exception:
        pass
    try:
        commit = subprocess.check_output(["git", "rev-parse", "HEAD"], text=True, stderr=subprocess.DEVNULL).strip()
    except Exception:
        pass
    return repo, commit


def resolve_repo_and_commit(repo_arg: Optional[str], commit_arg: Optional[str]) -> Tuple[str, str]:
    """Prioridad: argumento CLI > variable GITLAB_REPO > git remote."""
    git_repo, git_commit = detect_git_metadata()
    env_repo = os.getenv("GITLAB_REPO", "").strip()
    if env_repo:
        env_repo = parse_gitlab_repo_path(env_repo)
    repo = (repo_arg or "").strip() or env_repo or git_repo
    if repo_arg:
        repo = parse_gitlab_repo_path(repo_arg)
    commit = (commit_arg or "").strip() or git_commit
    return repo, commit


def counts_from_events(events: List[Dict[str, Any]]) -> Dict[str, int]:
    """Cuentas derivadas de las filas del CSV (garantiza coherencia exacta)."""
    counts = {k: 0 for k in CUENTAS_KEYS}
    for ev in events:
        cat = ev["categoria"]
        if cat == "carro":
            counts["carros"] += 1
        elif cat == "moto":
            counts["motos"] += 1
        elif cat == "autobus":
            counts["autobuses"] += 1
        elif cat == "peaton":
            counts["personas"] += 1
        if ev["infraccion"] == "si":
            counts["infracciones"] += 1
    return counts


def write_reporte_csv(events: List[Dict[str, Any]], path: str | Path) -> Path:
    p = Path(path)
    p.parent.mkdir(parents=True, exist_ok=True)
    with p.open("w", encoding="utf-8", newline="") as fh:
        writer = csv.DictWriter(fh, fieldnames=EXPECTED_CSV_COLUMNS)
        writer.writeheader()
        for ev in events:
            writer.writerow({k: ev[k] for k in EXPECTED_CSV_COLUMNS})
    return p


def build_salida(
    repo: str,
    commit: str,
    inicio_iso: str,
    fin_iso: str,
    video_name: str,
    counts: Dict[str, int],
) -> Dict[str, Any]:
    return {
        "reto": "video",
        "repositorio": repo,
        "commit": commit,
        "inicio": inicio_iso,
        "fin": fin_iso,
        "procesados": [{"archivo": video_name, "hora": fin_iso}],
        "cuentas": {k: int(counts[k]) for k in CUENTAS_KEYS},
    }


def write_json(data: Any, path: str | Path) -> Path:
    p = Path(path)
    p.parent.mkdir(parents=True, exist_ok=True)
    tmp = p.with_name(p.name + ".tmp")
    tmp.write_text(json.dumps(data, ensure_ascii=False, indent=2) + "\n", encoding="utf-8")
    os.replace(tmp, p)
    return p


def build_resumen(
    events: List[Dict[str, Any]],
    counts: Dict[str, int],
    stats: Dict[str, Any],
    light_runs: List[Any],
    openrouter_stats: Optional[Dict[str, Any]] = None,
) -> Dict[str, Any]:
    """Estadisticas extendidas (seccion 2 del enunciado) + diagnostico del pipeline."""

    def _pct(num: int, den: int) -> float:
        return round((num / den) * 100.0, 2) if den > 0 else 0.0

    rayado = sum(1 for e in events if e["categoria"] == "peaton" and e["evento"] == "cruce_rayado")
    indebido = sum(1 for e in events if e["categoria"] == "peaton" and e["evento"] == "cruce_indebido")
    peat_rojo = sum(
        1 for e in events if e["categoria"] == "peaton" and e["evento"] == "cruce_rayado" and e["infraccion"] == "si"
    )
    inf_cat = {
        cat: sum(1 for e in events if e["categoria"] == cat and e["infraccion"] == "si")
        for cat in ("carro", "moto", "autobus", "camion", "peaton")
    }
    return {
        "version_pipeline": "v6",
        "metricas_peatonales": {
            "total_cruces": counts["personas"],
            "por_rayado": rayado,
            "porcentaje_rayado": _pct(rayado, counts["personas"]),
            "fuera_del_rayado": indebido,
            "porcentaje_fuera_del_rayado": _pct(indebido, counts["personas"]),
            "en_rayado_con_semaforo_rojo": peat_rojo,
        },
        "flujo_vehicular": {
            "carros": counts["carros"],
            "motos": counts["motos"],
            "autobuses": counts["autobuses"],
            "camiones_infractores": inf_cat["camion"],
        },
        "infracciones": {
            "total": counts["infracciones"],
            "desglose_por_categoria": inf_cat,
            "tasa_infraccion_pct": {
                "carros": _pct(inf_cat["carro"], counts["carros"]),
                "motos": _pct(inf_cat["moto"], counts["motos"]),
                "autobuses": _pct(inf_cat["autobus"], counts["autobuses"]),
            },
        },
        "fases_semaforo_peatonal": light_runs,
        "diagnostico": stats,
        "openrouter_stats": openrouter_stats or {},
    }
````

### Archivo: `src/stage1_tracking.py`

````python
"""Etapa 1: YOLO + tracker sobre el video y volcado de pistas a tracks.jsonl (reanudable).

Cada linea de tracks.jsonl es un frame procesado:
    {"f": 1234, "t": 41.133, "l": "verde", "lc": 0.95,
     "d": [[track_id, categoria, conf, x1, y1, x2, y2], ...]}

Reanudacion: el estado se guarda en stage1_state.json cada `flush_cada_frames` frames
procesados. Si Colab se corta, al relanzar se descartan las lineas posteriores al ultimo
checkpoint y se continua desde ahi. El tracker nuevo arranca con IDs desplazados
(sesion * 1.000.000) para que nunca choquen con los IDs de sesiones anteriores.
"""

from __future__ import annotations

import hashlib
import json
import os
import time
from pathlib import Path
from typing import Any, Callable, Dict, List, Optional, Tuple

import cv2

from src.config_loader import build_scene_geometry, resolve_repo_path
from src.outputs import now_vet_iso
from src.tracker import DetectorTrackerProtocol, UltralyticsYOLOTracker
from src.traffic_light import PedestrianLightReader

TRACKS_FILENAME = "tracks.jsonl"
STATE_FILENAME = "stage1_state.json"
ID_OFFSET_POR_SESION = 1_000_000

# Claves que NO cambian lo que la etapa 1 escribe (se pueden tocar sin rehacer YOLO).
_TRACKING_SIN_EFECTO = ("flush_cada_frames", "device")
_SEMAFORO_SOLO_ETAPA2 = ("min_segmento_s", "estado_inicial_por_defecto")


def stage1_fingerprint(cfg: Dict[str, Any]) -> str:
    """Huella de la configuracion grabada en tracks.jsonl: tracking, lector del semaforo y su ROI.

    Si cambia (por ejemplo tras recalibrar el ROI del semaforo), tracks.jsonl ya no sirve y la
    etapa 1 debe rehacerse; los parametros de `conteo` no entran en la huella.
    """
    tracking = {k: v for k, v in cfg.get("tracking", {}).items() if k not in _TRACKING_SIN_EFECTO}
    semaforo = {k: v for k, v in cfg.get("semaforo", {}).items() if k not in _SEMAFORO_SOLO_ETAPA2}
    zonas = {k: v for k, v in cfg.get("zonas", {}).items() if str(k).startswith("semaforo")}
    blob = json.dumps({"tracking": tracking, "semaforo": semaforo, "zonas": zonas}, sort_keys=True, ensure_ascii=False)
    return hashlib.sha256(blob.encode("utf-8")).hexdigest()[:16]


def _atomic_write_json(path: Path, data: Any) -> None:
    tmp = path.with_name(path.name + ".tmp")
    tmp.write_text(json.dumps(data, ensure_ascii=False, indent=2), encoding="utf-8")
    os.replace(tmp, path)


def load_stage1_state(checkpoint_dir: str | Path) -> Optional[Dict[str, Any]]:
    p = Path(checkpoint_dir) / STATE_FILENAME
    if not p.exists():
        return None
    try:
        return json.loads(p.read_text(encoding="utf-8"))
    except (json.JSONDecodeError, OSError):
        return None


def truncate_tracks_file(path: Path, last_frame: int) -> Tuple[int, int]:
    """Conserva solo lineas validas con f <= last_frame (descarta lo escrito tras el ultimo checkpoint).

    Devuelve (lineas_conservadas, ultimo_frame_conservado); el ultimo es -1 si no queda ninguna.
    """
    if not path.exists():
        return 0, -1
    kept: List[str] = []
    seen = set()
    max_f = -1
    with path.open("r", encoding="utf-8") as fh:
        for line in fh:
            line = line.strip()
            if not line:
                continue
            try:
                rec = json.loads(line)
            except json.JSONDecodeError:
                continue
            f = int(rec.get("f", -1))
            if 0 <= f <= last_frame and f not in seen:
                seen.add(f)
                kept.append(line)
                max_f = max(max_f, f)
    tmp = path.with_name(path.name + ".tmp")
    tmp.write_text("\n".join(kept) + ("\n" if kept else ""), encoding="utf-8")
    os.replace(tmp, path)
    return len(kept), max_f


class Stage1Runner:
    """Ejecuta la etapa 1 con checkpoints en una carpeta persistente (ej. Google Drive)."""

    def __init__(
        self,
        cfg: Dict[str, Any],
        checkpoint_dir: str | Path,
        tracker_factory: Optional[Callable[[], DetectorTrackerProtocol]] = None,
    ) -> None:
        self.cfg = cfg
        self.ckpt_dir = Path(checkpoint_dir)
        self.ckpt_dir.mkdir(parents=True, exist_ok=True)
        self.tracker_factory = tracker_factory or self._default_factory

    @property
    def tracks_path(self) -> Path:
        return self.ckpt_dir / TRACKS_FILENAME

    @property
    def state_path(self) -> Path:
        return self.ckpt_dir / STATE_FILENAME

    def _default_factory(self) -> DetectorTrackerProtocol:
        t = self.cfg["tracking"]
        return UltralyticsYOLOTracker(
            model_name=t.get("modelo_yolo", "yolo11m.pt"),
            tracker_config=resolve_repo_path(t.get("tracker_config", "bytetrack.yaml")),
            conf_threshold=float(t.get("conf_threshold", 0.10)),
            iou_threshold=float(t.get("iou_threshold", 0.50)),
            imgsz=int(t.get("imgsz", 1280)),
            half=bool(t.get("half", True)),
            device=t.get("device"),
        )

    def _flush(self, buffer: List[str], state: Dict[str, Any]) -> None:
        if buffer:
            with self.tracks_path.open("a", encoding="utf-8") as fh:
                fh.write("\n".join(buffer) + "\n")
                fh.flush()
                try:
                    os.fsync(fh.fileno())
                except OSError:
                    pass
        _atomic_write_json(self.state_path, state)

    def run(self, video_path: str | Path, resume: bool = True, max_frames: Optional[int] = None) -> Dict[str, Any]:
        v_path = Path(video_path)
        if not v_path.exists():
            raise FileNotFoundError(f"No se encontro el video: {v_path}")
        cap = cv2.VideoCapture(str(v_path))
        if not cap.isOpened():
            raise RuntimeError(f"OpenCV no pudo abrir el video: {v_path}")

        fps = float(cap.get(cv2.CAP_PROP_FPS) or 0.0)
        if fps <= 1e-3 or fps > 240:
            fps = 30.0
        width = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
        height = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
        total_frames = int(cap.get(cv2.CAP_PROP_FRAME_COUNT))
        t_cfg = self.cfg["tracking"]
        stride = max(1, int(t_cfg.get("frame_stride", 2)))
        flush_every = max(1, int(t_cfg.get("flush_cada_frames", 300)))

        geom = build_scene_geometry(self.cfg, width, height)
        reader = PedestrianLightReader(geom.semaforo_roi, geom.semaforo_split_x, self.cfg["semaforo"])

        huella = stage1_fingerprint(self.cfg)
        state = load_stage1_state(self.ckpt_dir) if resume else None
        same_video = (
            state is not None
            and state.get("video_name") == v_path.name
            and int(state.get("total_frames", -1)) == total_frames
            and int(state.get("stride", -1)) == stride
        )
        if same_video and state.get("huella_config") != huella:
            print("[etapa1] AVISO: cambio la configuracion de tracking o del semaforo desde la ultima corrida; "
                  "se rehace la etapa 1 desde el frame 0.")
            same_video = False
        if not same_video:
            state = None
            if self.tracks_path.exists():
                self.tracks_path.unlink()
        if state is not None and state.get("completed"):
            cap.release()
            print(f"[etapa1] Ya completada para {v_path.name} ({state.get('frames_procesados', '?')} frames). Se reutiliza.")
            return self._meta(state)

        if state is None:
            state = {
                "version": "v6",
                "video_name": v_path.name,
                "video_path": str(v_path),
                "fps": fps,
                "width": width,
                "height": height,
                "total_frames": total_frames,
                "stride": stride,
                "huella_config": huella,
                "inicio": now_vet_iso(),
                "last_frame": -1,
                "session_idx": -1,
                "frames_procesados": 0,
                "completed": False,
                "sesiones": [],
            }
        else:
            kept, ultimo = truncate_tracks_file(self.tracks_path, int(state["last_frame"]))
            if ultimo < int(state["last_frame"]):
                # El estado se guardo pero parte de tracks.jsonl no llego a Drive: se reanuda desde lo que hay.
                print(f"[etapa1] AVISO: tracks.jsonl solo llega al frame {ultimo}; se reanuda desde ahi.")
                state["last_frame"] = ultimo
            state["frames_procesados"] = kept
            print(f"[etapa1] Reanudando {v_path.name} desde frame {int(state['last_frame']) + 1} ({kept} frames ya volcados)")

        state["session_idx"] = int(state.get("session_idx", -1)) + 1
        id_offset = int(state["session_idx"]) * ID_OFFSET_POR_SESION
        start_frame = int(state["last_frame"]) + 1
        if start_frame % stride != 0:
            start_frame += stride - (start_frame % stride)
        if start_frame > 0:
            # Avance secuencial (no seek): asi el numero de frame coincide exactamente con el del render,
            # que tambien decodifica el video en orden desde el frame 0.
            print(f"[etapa1] Avanzando hasta el frame {start_frame} en orden...", flush=True)
            for _ in range(start_frame):
                if not cap.grab():
                    break
        state["sesiones"].append({"sesion": state["session_idx"], "desde_frame": start_frame, "hora": now_vet_iso()})
        _atomic_write_json(self.state_path, state)

        tracker = self.tracker_factory()
        buffer: List[str] = []
        frame_idx = start_frame
        processed = 0
        reached_end = False
        t0 = time.time()
        try:
            while True:
                if max_frames is not None and processed >= max_frames:
                    break
                if frame_idx % stride != 0:
                    if not cap.grab():
                        reached_end = True
                        break
                    frame_idx += 1
                    continue
                ok, frame = cap.read()
                if not ok:
                    reached_end = True
                    break

                light = reader.read(frame)
                dets = tracker.track_frame(frame, frame_idx)
                rec = {
                    "f": frame_idx,
                    "t": round(frame_idx / fps, 3),
                    "l": light.label,
                    "lc": round(light.conf, 2),
                    "d": [
                        [
                            int(d.track_id) + id_offset,
                            d.categoria,
                            round(float(d.conf), 3),
                            round(float(d.bbox[0]), 1),
                            round(float(d.bbox[1]), 1),
                            round(float(d.bbox[2]), 1),
                            round(float(d.bbox[3]), 1),
                        ]
                        for d in dets
                    ],
                }
                buffer.append(json.dumps(rec, separators=(",", ":"), ensure_ascii=False))
                state["last_frame"] = frame_idx
                state["frames_procesados"] = int(state.get("frames_procesados", 0)) + 1
                processed += 1
                frame_idx += 1

                if processed % flush_every == 0:
                    self._flush(buffer, state)
                    buffer = []
                    elapsed = max(1e-6, time.time() - t0)
                    speed = processed / elapsed
                    remaining = max(0, (total_frames - frame_idx) // stride)
                    print(
                        f"[etapa1] frame {frame_idx}/{total_frames} | {speed:.1f} frames/s | "
                        f"video {frame_idx / fps:.0f}s | ETA {remaining / max(speed, 1e-6) / 60:.1f} min",
                        flush=True,
                    )
        finally:
            cap.release()

        if reached_end:
            if total_frames > 0 and frame_idx < int(total_frames * 0.98):
                print(f"[etapa1] AVISO: la lectura termino en el frame {frame_idx} de {total_frames} declarados "
                      "(posible frame corrupto). Revisa el video si las cuentas parecen bajas.")
            state["completed"] = True
            state["fin_etapa1"] = now_vet_iso()
        self._flush(buffer, state)
        print(f"[etapa1] Sesion {state['session_idx']} termino: {processed} frames en {time.time() - t0:.0f}s | completa={state['completed']}")
        return self._meta(state)

    def _meta(self, state: Dict[str, Any]) -> Dict[str, Any]:
        meta = dict(state)
        meta["tracks_path"] = str(self.tracks_path)
        return meta
````

## Prompt 5: Etapa 2 (conteo con las reglas del reto)

Copia desde aqui hasta el final de esta seccion:

````text
PROMPT 5 de 9. Crea o reemplaza estos archivos con el contenido EXACTO de cada bloque (sin cambiar ni un caracter). Cuando termines, responde solo con la lista de rutas creadas y espera el siguiente prompt.
````

### Archivo: `src/counting.py`

````python
"""Etapa 2: conteo offline a partir de tracks.jsonl segun la seccion 3 del enunciado.

Reglas implementadas:
- Vehiculo contado = su punto de apoyo pasa de aguas arriba (antes de la linea de detencion) a
  aguas abajo (la cruzo) y no regresa. Funciona para recto, giro a la izquierda y a la derecha.
- Infraccion vehicular = cruza la linea mientras el semaforo PEATONAL esta en VERDE.
- Peaton contado = cruza la compuerta central (x = compuerta_x) dentro de la zona peatonal
  (rayado + franja de ~12 m). Dentro del rayado ampliado => cruce_rayado; fuera => cruce_indebido.
- Infraccion peatonal = cruce_indebido (cualquier luz) o cruce_rayado con semaforo peatonal ROJO.
- Camion: sin cuenta propia; solo suma en infracciones.
- Union de IDs (stitching): solo une fragmentos INCOMPLETOS, nunca rompe un conteo ya valido.
"""

from __future__ import annotations

import bisect
import json
import math
from collections import defaultdict
from dataclasses import dataclass, field
from pathlib import Path
from typing import Any, Callable, Dict, List, Optional, Sequence, Tuple

import numpy as np

from src.config_loader import SceneGeometry
from src.geometry import bbox_iou, point_in_polygon, polygon_signed_distance, stopline_signed_distance
from src.outputs import counts_from_events, format_mmss
from src.traffic_light import ROJO, VERDE, LightTimeline, smooth_light_labels

VEHICULOS_4R = ("carro", "autobus", "camion")
Box = Tuple[float, float, float, float]


# --------------------------------------------------------------------------------------
# Estructuras
# --------------------------------------------------------------------------------------
@dataclass
class Obs:
    f: int
    t: float
    cat: str
    conf: float
    box: Box

    @property
    def foot(self) -> Tuple[float, float]:
        return ((self.box[0] + self.box[2]) * 0.5, self.box[3])

    @property
    def width(self) -> float:
        return max(0.0, self.box[2] - self.box[0])

    @property
    def height(self) -> float:
        return max(0.0, self.box[3] - self.box[1])

    @property
    def area(self) -> float:
        return self.width * self.height


@dataclass
class Track:
    tid: int
    obs: List[Obs] = field(default_factory=list)
    members: List[int] = field(default_factory=list)

    @property
    def t0(self) -> float:
        return self.obs[0].t

    @property
    def t1(self) -> float:
        return self.obs[-1].t

    def votes(self) -> Dict[str, float]:
        v: Dict[str, float] = defaultdict(float)
        for o in self.obs:
            v[o.cat] += max(0.05, o.conf)
        return dict(v)

    def group(self, peso_moto: float = 1.0) -> str:
        """Grupo dominante. peso_moto > 1 favorece 'moto': YOLO suele etiquetar la moto con su conductor
        como carro o persona en parte de los frames."""
        v = self.votes()
        groups = {
            "peaton": v.get("peaton", 0.0),
            "bicicleta": v.get("bicicleta", 0.0),
            "moto": v.get("moto", 0.0) * peso_moto,
            "4r": sum(v.get(c, 0.0) for c in VEHICULOS_4R),
        }
        return max(groups, key=lambda k: groups[k])

    def mean_conf(self) -> float:
        return float(np.mean([o.conf for o in self.obs])) if self.obs else 0.0


@dataclass
class TracksData:
    frames: List[int]
    times: List[float]
    light_raw: List[str]
    tracks: Dict[int, Track]
    two_wheel_boxes: Dict[int, List[Box]]
    frame_dets: Dict[int, List[list]]


@dataclass
class VehicleCrossing:
    t_cross: float
    x_cross: float
    box: Box
    f_cross: int


@dataclass
class PedCrossing:
    t_gate: float
    foot_gate: Tuple[float, float]
    en_rayado: bool
    t_light: float


@dataclass
class CountResult:
    events: List[Dict[str, Any]]
    counts: Dict[str, int]
    light: LightTimeline
    track_status: Dict[int, Dict[str, Any]]
    stats: Dict[str, Any]


# resolver(track, clase_base, conf_media, t_cruce=None) -> clase o None
ClassResolver = Callable[..., Optional[str]]


# --------------------------------------------------------------------------------------
# Carga
# --------------------------------------------------------------------------------------
def load_tracks(path: str | Path, keep_frame_dets: bool = False) -> TracksData:
    """Lee tracks.jsonl de la etapa 1."""
    records: Dict[int, Dict[str, Any]] = {}
    with Path(path).open("r", encoding="utf-8") as fh:
        for line in fh:
            line = line.strip()
            if not line:
                continue
            try:
                rec = json.loads(line)
            except json.JSONDecodeError:
                continue
            f = int(rec.get("f", -1))
            if f < 0 or f in records:
                continue
            records[f] = rec

    frames: List[int] = []
    times: List[float] = []
    light_raw: List[str] = []
    tracks: Dict[int, Track] = {}
    two_wheel: Dict[int, List[Box]] = defaultdict(list)
    frame_dets: Dict[int, List[list]] = {}

    for f in sorted(records):
        rec = records[f]
        t = float(rec.get("t", 0.0))
        frames.append(f)
        times.append(t)
        light_raw.append(str(rec.get("l", "?")))
        dets = rec.get("d", []) or []
        if keep_frame_dets:
            frame_dets[f] = dets
        for d in dets:
            if len(d) < 7:
                continue
            tid = int(d[0])
            cat = str(d[1])
            box: Box = (float(d[3]), float(d[4]), float(d[5]), float(d[6]))
            tr = tracks.get(tid)
            if tr is None:
                tr = Track(tid=tid, members=[tid])
                tracks[tid] = tr
            tr.obs.append(Obs(f=f, t=t, cat=cat, conf=float(d[2]), box=box))
            if cat in ("moto", "bicicleta"):
                two_wheel[f].append(box)
    return TracksData(frames, times, light_raw, tracks, dict(two_wheel), frame_dets)


# --------------------------------------------------------------------------------------
# Union de fragmentos (stitching)
# --------------------------------------------------------------------------------------
def _velocity(obs: Sequence[Obs], tail: bool, k: int = 5) -> Tuple[float, float]:
    seg = list(obs[-k:]) if tail else list(obs[:k])
    if len(seg) < 2:
        return (0.0, 0.0)
    dt = seg[-1].t - seg[0].t
    if dt <= 1e-6:
        return (0.0, 0.0)
    (x0, y0), (x1, y1) = seg[0].foot, seg[-1].foot
    return ((x1 - x0) / dt, (y1 - y0) / dt)


def stitch_tracks(
    tracks: List[Track],
    gap_max_s: float,
    dist_max_px: float,
    speed_min_px_s: float,
    size_factor: float = 0.6,
) -> Tuple[List[Track], int]:
    """Une fragmentos consecutivos del mismo objeto. Devuelve (cadenas, numero_de_uniones)."""
    tracks = [t for t in tracks if t.obs]
    if len(tracks) < 2:
        return [Track(tid=t.tid, obs=list(t.obs), members=list(t.members)) for t in tracks], 0

    by_start = sorted(tracks, key=lambda tr: tr.t0)
    starts = [tr.t0 for tr in by_start]
    candidates: List[Tuple[float, int, int]] = []
    for a in tracks:
        va = _velocity(a.obs, tail=True)
        ax, ay = a.obs[-1].foot
        thr = max(dist_max_px, size_factor * a.obs[-1].width)
        lo = bisect.bisect_right(starts, a.t1)
        hi = bisect.bisect_right(starts, a.t1 + gap_max_s)
        for b in by_start[lo:hi]:
            if b.tid == a.tid:
                continue
            gap = b.t0 - a.t1
            if gap <= 0:
                continue
            px = ax + va[0] * gap
            py = ay + va[1] * gap
            bx, by = b.obs[0].foot
            dist = math.hypot(bx - px, by - py)
            if dist > thr:
                continue
            vb = _velocity(b.obs, tail=False)
            moving_a = math.hypot(*va) > speed_min_px_s
            moving_b = math.hypot(*vb) > speed_min_px_s
            if moving_a and moving_b and (va[0] * vb[0] + va[1] * vb[1]) < 0:
                continue
            cost = dist / max(thr, 1e-6) + 0.25 * gap / max(gap_max_s, 1e-6)
            candidates.append((cost, a.tid, b.tid))

    candidates.sort()
    nxt: Dict[int, int] = {}
    prv: Dict[int, int] = {}
    for _, a_id, b_id in candidates:
        if a_id in nxt or b_id in prv:
            continue
        nxt[a_id] = b_id
        prv[b_id] = a_id

    by_id = {tr.tid: tr for tr in tracks}
    chains: List[Track] = []
    for tr in tracks:
        if tr.tid in prv:
            continue
        chain = Track(tid=tr.tid, obs=list(tr.obs), members=list(tr.members))
        cur = tr.tid
        while cur in nxt:
            cur = nxt[cur]
            nb = by_id[cur]
            chain.obs.extend(nb.obs)
            chain.members.extend(nb.members)
        chain.obs.sort(key=lambda o: o.f)
        chains.append(chain)
    return chains, len(nxt)


# --------------------------------------------------------------------------------------
# Vehiculos
# --------------------------------------------------------------------------------------
def _rescate_inicio_en_linea(
    track: Track, d: List[float], geom: SceneGeometry, vcfg: Dict[str, Any]
) -> Optional[VehicleCrossing]:
    """Moto que aparece ya sobre la linea (estaba tapada por la cola de carros) y luego atraviesa el rayado.

    Se cuenta si la pista NACE a menos de `rescate_max_d_inicio` (fraccion de H) pasada la linea y llega a
    `rescate_min_d_max` aguas abajo. Un fragmento que nace a mitad del rayado no entra (evita dobles cuentas).
    """
    max_ini = float(vcfg.get("rescate_max_d_inicio", 0.03))
    min_max = float(vcfg.get("rescate_min_d_max", 0.15))
    if not d or d[0] > max_ini or d[0] < -float(vcfg.get("margen_aguas_arriba", 0.004)) * 3 or max(d) < min_max:
        return None
    o0 = track.obs[0]
    w = geom.width
    if not (float(vcfg.get("x_min_cruce", 0.0)) * w <= o0.foot[0] <= float(vcfg.get("x_max_cruce", 1.0)) * w):
        return None
    return VehicleCrossing(t_cross=o0.t, x_cross=o0.foot[0], box=o0.box, f_cross=o0.f)


def find_stopline_crossing(
    track: Track, geom: SceneGeometry, vcfg: Dict[str, Any], rescate: bool = False
) -> Optional[VehicleCrossing]:
    obs = track.obs
    if len(obs) < int(vcfg.get("min_detecciones", 3)):
        return None
    m_up = float(vcfg.get("margen_aguas_arriba", 0.004))
    m_down = float(vcfg.get("margen_aguas_abajo", 0.035))
    max_back = float(vcfg.get("max_frac_regreso", 0.2))
    d = [stopline_signed_distance(o.foot, geom.linea_detencion, geom.height) for o in obs]

    seen_up = False
    k: Optional[int] = None
    for i, di in enumerate(d):
        if di <= -m_up:
            seen_up = True
        elif seen_up and di >= m_down:
            k = i
            break
    if k is None:
        return _rescate_inicio_en_linea(track, d, geom, vcfg) if rescate else None

    post = d[k:]
    if len(post) >= 3 and sum(1 for v in post if v < 0) / len(post) > max_back:
        return None

    j = max(i for i in range(k) if d[i] <= 0)
    d0, d1 = d[j], d[j + 1]
    frac = (0.0 - d0) / (d1 - d0) if d1 > d0 else 1.0
    frac = min(1.0, max(0.0, frac))
    o0, o1 = obs[j], obs[j + 1]
    t_cross = o0.t + frac * (o1.t - o0.t)
    x_cross = o0.foot[0] + frac * (o1.foot[0] - o0.foot[0])
    w = geom.width
    if not (float(vcfg.get("x_min_cruce", 0.0)) * w <= x_cross <= float(vcfg.get("x_max_cruce", 1.0)) * w):
        return None
    return VehicleCrossing(t_cross=t_cross, x_cross=x_cross, box=o1.box, f_cross=o1.f)


def classify_4r(track: Track, vcfg: Dict[str, Any]) -> Tuple[str, bool, float]:
    """Clase base de un vehiculo de 4 ruedas + bandera de ambiguedad."""
    votes = track.votes()
    four = {c: votes.get(c, 0.0) for c in VEHICULOS_4R}
    total = sum(four.values())
    if total <= 0:
        return "carro", True, track.mean_conf()
    shares = {c: four[c] / total for c in four}
    ordered = sorted(shares.items(), key=lambda kv: kv[1], reverse=True)
    top, _ = ordered[0]
    second_share = ordered[1][1]
    umbral_bus = float(vcfg.get("umbral_bus", 0.35))
    if shares["autobus"] >= umbral_bus:
        base = "autobus"
    else:
        base = top
    ambiguous = (
        top == "camion"
        or second_share >= float(vcfg.get("umbral_ambiguedad_clase", 0.25))
        or (base == "autobus" and shares["autobus"] < 0.6)
    )
    return base, ambiguous, track.mean_conf()


def _median_common_iou(a: Track, b: Track) -> Tuple[float, int]:
    boxes_a = {o.f: o.box for o in a.obs}
    ious = [bbox_iou(boxes_a[o.f], o.box) for o in b.obs if o.f in boxes_a]
    if not ious:
        return 0.0, 0
    return float(np.median(ious)), len(ious)


def _dedup_vehicle_candidates(cands: List[Dict[str, Any]], vcfg: Dict[str, Any]) -> Tuple[List[Dict[str, Any]], int]:
    """Elimina dobles conteos del mismo vehiculo detectado con dos IDs a la vez (ej. bus + camion)."""
    window = float(vcfg.get("dedup_ventana_s", 0.8))
    iou_4r = float(vcfg.get("dedup_iou_4ruedas", 0.5))
    iou_moto = float(vcfg.get("dedup_iou_moto", 0.7))
    cands = sorted(cands, key=lambda c: c["crossing"].t_cross)
    keep = [True] * len(cands)
    for i in range(len(cands)):
        if not keep[i]:
            continue
        for j in range(i + 1, len(cands)):
            if cands[j]["crossing"].t_cross - cands[i]["crossing"].t_cross > window:
                break
            if not keep[j]:
                continue
            if (cands[i]["group"] == "moto") != (cands[j]["group"] == "moto"):
                continue
            thr = iou_moto if cands[i]["group"] == "moto" else iou_4r
            med, n_common = _median_common_iou(cands[i]["track"], cands[j]["track"])
            same = (n_common >= 2 and med >= thr) or (
                n_common == 0 and bbox_iou(cands[i]["crossing"].box, cands[j]["crossing"].box) >= max(thr, 0.6)
            )
            if not same:
                continue
            if len(cands[j]["track"].obs) > len(cands[i]["track"].obs):
                keep[i] = False
                break
            keep[j] = False
    kept = [c for c, k in zip(cands, keep) if k]
    return kept, len(cands) - len(kept)


# --------------------------------------------------------------------------------------
# Peatones
# --------------------------------------------------------------------------------------
def _on_two_wheeler(pbox: Box, wboxes: Sequence[Box]) -> bool:
    px1, py1, px2, py2 = pbox
    pw = max(1.0, px2 - px1)
    pcx = (px1 + px2) * 0.5
    for mb in wboxes:
        mx1, my1, mx2, my2 = mb
        mw = max(1.0, mx2 - mx1)
        mh = max(1.0, my2 - my1)
        if bbox_iou(pbox, mb) >= 0.12:
            return True
        horiz = (mx1 - 0.15 * mw) <= pcx <= (mx2 + 0.15 * mw)
        vert = (my1 - 0.35 * mh) <= py2 <= (my2 + 0.25 * mh)
        overlap_x = max(0.0, min(px2, mx2) - max(px1, mx1)) / min(pw, mw)
        if horiz and vert and overlap_x >= 0.35:
            return True
    return False


def _median_speed_x(obs: Sequence[Obs], target_dt: float = 0.5) -> float:
    if len(obs) < 2:
        return 0.0
    dts = [obs[i + 1].t - obs[i].t for i in range(len(obs) - 1) if obs[i + 1].t > obs[i].t]
    if not dts:
        return 0.0
    step = max(1, int(round(target_dt / max(1e-6, float(np.median(dts))))))
    speeds = []
    for i in range(0, len(obs) - step):
        dt = obs[i + step].t - obs[i].t
        if dt > 1e-6:
            speeds.append(abs(obs[i + step].foot[0] - obs[i].foot[0]) / dt)
    if not speeds:
        dt = obs[-1].t - obs[0].t
        return abs(obs[-1].foot[0] - obs[0].foot[0]) / dt if dt > 1e-6 else 0.0
    return float(np.median(speeds))


def evaluate_pedestrian(
    track: Track,
    geom: SceneGeometry,
    pcfg: Dict[str, Any],
    two_wheel_boxes: Dict[int, List[Box]],
) -> Optional[PedCrossing]:
    W, H = geom.width, geom.height
    obs = list(track.obs)
    if pcfg.get("ignorar_cortados_borde_inferior", True):
        lim = float(pcfg.get("borde_inferior_rel", 0.985)) * H
        obs = [o for o in obs if o.box[3] < lim]
    if pcfg.get("excluir_primer_plano", True):
        obs = [o for o in obs if not (o.box[3] >= 0.94 * H and o.height >= 0.32 * H)]
    if len(obs) < int(pcfg.get("min_detecciones", 5)):
        return None

    rider_hits = sum(1 for o in obs if _on_two_wheeler(o.box, two_wheel_boxes.get(o.f, [])))
    if rider_hits / len(obs) >= float(pcfg.get("frac_max_solape_moto", 0.4)):
        return None
    if _median_speed_x(obs) > float(pcfg.get("vel_max_rel_s", 0.35)) * W:
        return None

    xs = [o.foot[0] for o in obs]
    if max(xs) - min(xs) < float(pcfg.get("min_span_x", 0.08)) * W:
        return None

    gx, mg = geom.compuerta_x, geom.compuerta_margen
    last_side, last_idx = 0, -1
    pair: Optional[Tuple[int, int]] = None
    for i, x in enumerate(xs):
        side = -1 if x <= gx - mg else (1 if x >= gx + mg else 0)
        if side == 0:
            continue
        if last_side != 0 and side != last_side:
            pair = (last_idx, i)
            break
        last_side, last_idx = side, i
    if pair is None:
        return None

    a, b = pair
    t_gate = 0.5 * (obs[a].t + obs[b].t)
    foot_gate = (gx, 0.5 * (obs[a].foot[1] + obs[b].foot[1]))
    for i in range(a, b):
        x0, x1 = xs[i], xs[i + 1]
        if (x0 - gx) * (x1 - gx) <= 0 and x0 != x1:
            frac = (gx - x0) / (x1 - x0)
            t_gate = obs[i].t + frac * (obs[i + 1].t - obs[i].t)
            foot_gate = (gx, obs[i].foot[1] + frac * (obs[i + 1].foot[1] - obs[i].foot[1]))
            break

    if not point_in_polygon(foot_gate, geom.zona_peatonal):
        return None

    win = float(pcfg.get("ventana_rayado_x", 0.12)) * W
    near = [o.foot for o in obs if abs(o.foot[0] - gx) <= win] or [foot_gate]
    margin = float(pcfg.get("margen_rayado_rel", 0.03)) * H
    inside = sum(1 for p in near if polygon_signed_distance(p, geom.rayado) >= -margin)
    en_rayado = inside / len(near) >= 0.5

    t_light = max(obs[0].t, t_gate - float(pcfg.get("lookback_semaforo_s", 3.0)))
    return PedCrossing(t_gate=t_gate, foot_gate=foot_gate, en_rayado=en_rayado, t_light=t_light)


# --------------------------------------------------------------------------------------
# Conteo principal
# --------------------------------------------------------------------------------------
def _event(t: float, cat: str, tid: int, light: str, evento: str, infr: bool, members: List[int]) -> Dict[str, Any]:
    return {
        "timestamp": format_mmss(t),
        "timestamp_s": round(float(t), 2),
        "categoria": cat,
        "id_seguimiento": int(tid),
        "estado_semaforo_peatonal": light,
        "evento": evento,
        "infraccion": "si" if infr else "no",
        "miembros": [int(m) for m in members],
    }


def count_from_tracks(
    data: TracksData,
    cfg: Dict[str, Any],
    geom: SceneGeometry,
    class_resolver: Optional[ClassResolver] = None,
) -> CountResult:
    conteo = cfg["conteo"]
    vcfg = conteo["vehiculos"]
    pcfg = conteo["peatones"]
    scfg = conteo.get("stitching", {})
    sem_cfg = cfg["semaforo"]
    W = geom.width
    stitch_on = bool(scfg.get("habilitado", True))

    smoothed = smooth_light_labels(
        data.times,
        data.light_raw,
        float(sem_cfg.get("min_segmento_s", 2.5)),
        default=str(sem_cfg.get("estado_inicial_por_defecto", ROJO)),
    )
    light = LightTimeline(data.times, smoothed)

    peso_moto = float(vcfg.get("peso_voto_moto", 1.0))
    groups: Dict[str, List[Track]] = defaultdict(list)
    for tr in data.tracks.values():
        if tr.obs:
            groups[tr.group(peso_moto)].append(tr)

    stats: Dict[str, Any] = {
        "frames_procesados": len(data.frames),
        "pistas_por_grupo": {g: len(v) for g, v in groups.items()},
        "uniones_stitching": {},
        "duplicados_eliminados": 0,
        "consultas_clase": 0,
        "clases_cambiadas_por_modelo": 0,
        "descartados_por_modelo": 0,
    }

    # ---------------- Vehiculos ----------------
    veh_cands: List[Dict[str, Any]] = []
    for gname, key in (("4r", "4ruedas"), ("moto", "moto")):
        trs = [t for t in groups.get(gname, []) if len(t.obs) >= 2]
        rescate = gname == "moto" and bool(vcfg.get("rescate_moto_inicio_en_linea", False))
        crossing = {t.tid: find_stopline_crossing(t, geom, vcfg, rescate) for t in trs}
        if stitch_on:
            completos = [t for t in trs if crossing[t.tid] is not None]
            incompletos = [t for t in trs if crossing[t.tid] is None]
            chains, n_links = stitch_tracks(
                incompletos,
                gap_max_s=float(scfg.get(f"gap_max_s_{key}", 1.0)),
                dist_max_px=float(scfg.get(f"dist_max_rel_{key}", 0.05)) * W,
                speed_min_px_s=0.03 * W,
            )
            stats["uniones_stitching"][gname] = n_links
            for ch in chains:
                if len(ch.members) > 1:
                    crossing[ch.tid] = find_stopline_crossing(ch, geom, vcfg, rescate)
            trs = completos + chains
        for t in trs:
            c = crossing.get(t.tid)
            if c is not None:
                veh_cands.append({"track": t, "crossing": c, "group": gname})

    veh_cands, n_dup = _dedup_vehicle_candidates(veh_cands, vcfg)
    stats["duplicados_eliminados"] = n_dup

    events: List[Dict[str, Any]] = []
    track_status: Dict[int, Dict[str, Any]] = {}
    camion_como = str(vcfg.get("camion_como", "carro"))
    incluir_camion_legal = bool(conteo.get("incluir_camiones_legales_en_csv", False))
    use_model = bool(vcfg.get("usar_decision_model_clase", True)) and class_resolver is not None

    for cand in veh_cands:
        t: Track = cand["track"]
        c: VehicleCrossing = cand["crossing"]
        if cand["group"] == "moto":
            cat = "moto"
        else:
            base, ambiguous, mconf = classify_4r(t, vcfg)
            resolved: Optional[str] = None
            if ambiguous and use_model:
                stats["consultas_clase"] += 1
                resolved = class_resolver(t, base, mconf, t_cruce=c.t_cross)  # type: ignore[misc]
            if resolved == "descartar":
                stats["descartados_por_modelo"] += 1
                continue
            if resolved in ("carro", "moto", "autobus", "camion"):
                if resolved != base:
                    stats["clases_cambiadas_por_modelo"] += 1
                cat = resolved
            else:
                cat = base
                if cat == "camion":
                    cat = camion_como if camion_como in ("camion", "carro", "autobus") else "carro"

        estado = light.at(c.t_cross)
        infr = estado == VERDE
        evento = "cruce_en_rojo" if infr else "transito_legal"
        if cat == "camion" and not infr and not incluir_camion_legal:
            for m in t.members:
                track_status[m] = {"chain": t.tid, "cat": cat, "infr": False, "contado": False}
            continue
        events.append(_event(c.t_cross, cat, t.tid, estado, evento, infr, t.members))
        for m in t.members:
            track_status[m] = {"chain": t.tid, "cat": cat, "infr": infr, "contado": cat != "camion"}

    # ---------------- Peatones ----------------
    peds = [t for t in groups.get("peaton", []) if len(t.obs) >= 2]
    ped_eval = {t.tid: evaluate_pedestrian(t, geom, pcfg, data.two_wheel_boxes) for t in peds}
    if stitch_on:
        completos = [t for t in peds if ped_eval[t.tid] is not None]
        incompletos = [t for t in peds if ped_eval[t.tid] is None]
        chains, n_links = stitch_tracks(
            incompletos,
            gap_max_s=float(scfg.get("gap_max_s_peaton", 1.0)),
            dist_max_px=float(scfg.get("dist_max_rel_peaton", 0.04)) * W,
            speed_min_px_s=0.01 * W,
        )
        stats["uniones_stitching"]["peaton"] = n_links
        for ch in chains:
            if len(ch.members) > 1:
                ped_eval[ch.tid] = evaluate_pedestrian(ch, geom, pcfg, data.two_wheel_boxes)
        peds = completos + chains

    for t in peds:
        pc = ped_eval.get(t.tid)
        if pc is None:
            continue
        estado = light.at(pc.t_light)
        evento = "cruce_rayado" if pc.en_rayado else "cruce_indebido"
        infr = (not pc.en_rayado) or estado == ROJO
        events.append(_event(pc.t_gate, "peaton", t.tid, estado, evento, infr, t.members))
        for m in t.members:
            track_status[m] = {"chain": t.tid, "cat": "peaton", "infr": infr, "contado": True}

    events.sort(key=lambda e: (e["timestamp_s"], e["id_seguimiento"]))
    counts = counts_from_events(events)
    stats["fases_semaforo"] = len(light.runs())
    return CountResult(events=events, counts=counts, light=light, track_status=track_status, stats=stats)


# --------------------------------------------------------------------------------------
# Desambiguacion de clase con el modelo de decision (opcional)
# --------------------------------------------------------------------------------------
def letterbox_square(crop: np.ndarray, side: int = 384) -> np.ndarray:
    """Centra el recorte en un lienzo cuadrado side x side (ampliando si es pequeno).

    La API de decisiones de OpenRouter rechaza imagenes con algun lado < 280 px (HTTP 400
    invalid_image), y encode_image_b64 reduce el lado mayor a 384. Un lienzo de 384x384 cumple ambas.
    """
    import cv2

    h, w = crop.shape[:2]
    scale = side / float(max(h, w))
    nw = min(side, max(1, int(round(w * scale))))
    nh = min(side, max(1, int(round(h * scale))))
    interp = cv2.INTER_CUBIC if scale > 1.0 else cv2.INTER_AREA
    resized = cv2.resize(crop, (nw, nh), interpolation=interp)
    canvas = np.full((side, side, 3), 114, dtype=np.uint8)
    y0 = (side - nh) // 2
    x0 = (side - nw) // 2
    canvas[y0:y0 + nh, x0:x0 + nw] = resized
    return canvas


def build_class_resolver(
    video_path: str | Path, optimizer: Any, lado_lienzo: int = 384, ventana_cruce_s: float = 1.0
) -> ClassResolver:
    """Devuelve una funcion que recorta el mejor frame del vehiculo y consulta el modelo de decision."""
    import cv2

    cap_holder: Dict[str, Any] = {"cap": None}

    def _grab(frame_idx: int):
        cap = cap_holder["cap"]
        if cap is None:
            cap = cv2.VideoCapture(str(video_path))
            cap_holder["cap"] = cap
        cap.set(cv2.CAP_PROP_POS_FRAMES, int(frame_idx))
        ok, frame = cap.read()
        return frame if ok else None

    def resolver(track: Track, base: str, mconf: float, t_cruce: Optional[float] = None) -> Optional[str]:
        if optimizer is None:
            return None
        # Foto del vehiculo JUSTO DESPUES de cruzar la linea: si el tracker o el stitching mezclaron dos
        # vehiculos (ej. un bus detenido en la cola y el carro que pasa delante), la caja mas grande de toda
        # la pista puede ser la del otro. Lo que esta aguas abajo tras el cruce es el que cruzo.
        # Orden de preferencia: [t_cruce, t_cruce + ventana] -> [t_cruce - ventana, t_cruce + ventana] -> pista.
        obs = list(track.obs)
        if t_cruce is not None:
            for lo, hi in ((t_cruce, t_cruce + ventana_cruce_s), (t_cruce - ventana_cruce_s, t_cruce + ventana_cruce_s)):
                cerca = [o for o in obs if lo <= o.t <= hi]
                if any(o.box[0] > 4 and o.box[1] > 4 for o in cerca):
                    obs = cerca
                    break
        best = None
        for o in obs:
            x1, y1, x2, y2 = o.box
            if x1 <= 4 or y1 <= 4:
                continue
            if best is None or o.area > best.area:
                best = o
        if best is None:
            best = max(obs, key=lambda o: o.area)
        frame = _grab(best.f)
        if frame is None:
            return None
        h, w = frame.shape[:2]
        x1, y1, x2, y2 = best.box
        pad_x = 0.08 * (x2 - x1)
        pad_y = 0.08 * (y2 - y1)
        xa = max(0, int(x1 - pad_x))
        ya = max(0, int(y1 - pad_y))
        xb = min(w, int(x2 + pad_x))
        yb = min(h, int(y2 + pad_y))
        if xb - xa < 8 or yb - ya < 8:
            return None
        crop = letterbox_square(frame[ya:yb, xa:xb], lado_lienzo)
        client = getattr(optimizer, "client", None)
        errores_antes = getattr(getattr(client, "stats", None), "errors", 0)
        try:
            cat, _prob, source = optimizer.disambiguate_vehicle_class(
                crop_bgr=crop, yolo_class=base, yolo_conf=mconf, class_oscillating=True
            )
        except Exception as exc:  # la API nunca debe tumbar el conteo
            print(f"[clase] Error consultando modelo de decision: {exc}")
            cat, source = base, "yolo"
        if source != "yolo":
            return cat
        # Respaldo: si el endpoint de decisiones (alfa) fallo, preguntar al VLM de chat (fallback_vlm_model)
        if client is None or getattr(getattr(client, "stats", None), "errors", 0) <= errores_antes:
            return None
        return _clase_por_vlm(client, crop, base)

    return resolver


PROMPT_CLASE_VLM = (
    "Recorte de un vehiculo en una avenida urbana en Venezuela, visto desde una camara de trafico. "
    "Clasificacion inicial de YOLO: {yolo}. Elige la categoria vial del vehiculo principal:\n"
    "- carro: automovil particular, sedan, hatchback, SUV o camioneta pickup particular.\n"
    "- moto: motocicleta o scooter motorizado de dos ruedas.\n"
    "- autobus: autobus, buseta, microbus o camioneta de transporte publico de pasajeros.\n"
    "- camion: camion de carga, cava, volteo o gandola comercial (no transporte de pasajeros).\n"
    "- descartar: no es un vehiculo motorizado valido.\n"
    'Responde SOLO JSON: {{"categoria": "<una de las anteriores>", "confianza": <0 a 1>}}'
)


def _clase_por_vlm(client: Any, crop: np.ndarray, base: str) -> Optional[str]:
    """Clase segun el VLM de respaldo; None si falla o duda. max_tokens alto: los modelos con razonamiento
    gastan tokens antes de responder y con un limite corto devuelven contenido vacio."""
    try:
        j = client.vlm_verify_json(PROMPT_CLASE_VLM.format(yolo=base), crop, max_tokens=400)
    except Exception as exc:  # contenido vacio o JSON invalido: seguir con YOLO
        print(f"[clase] Respaldo VLM sin respuesta valida: {exc}")
        return None
    if not isinstance(j, dict):
        return None
    cat = str(j.get("categoria", "")).strip().lower()
    try:
        conf = float(j.get("confianza", 0.0))
    except (TypeError, ValueError):
        conf = 0.0
    if cat in ("carro", "moto", "autobus", "camion", "descartar") and conf >= 0.55:
        return cat
    return None
````

## Prompt 6: Etapa 3 (render) y orquestador

Copia desde aqui hasta el final de esta seccion:

````text
PROMPT 6 de 9. Crea o reemplaza estos archivos con el contenido EXACTO de cada bloque (sin cambiar ni un caracter). Cuando termines, responde solo con la lista de rutas creadas y espera el siguiente prompt.
````

### Archivo: `src/render.py`

````python
"""Etapa 3: video_auditado.mp4 con cajas, IDs, estado del semaforo y panel de contadores.

Se dibuja sobre los frames procesados en la etapa 1 (mismo stride), reducidos a 960x544, y se
codifica con ffmpeg/libx264 (respaldo: OpenCV mp4v). Los contadores del panel se derivan de los
mismos eventos del CSV, por lo que el video siempre es coherente con salida.json.
"""

from __future__ import annotations

import bisect
import shutil
import subprocess
from pathlib import Path
from typing import Any, Dict, List, Optional, Tuple

import cv2
import numpy as np

from src.config_loader import SceneGeometry
from src.counting import CountResult, TracksData
from src.geometry import polygon_y_range_at
from src.outputs import format_mmss
from src.traffic_light import VERDE

COLOR_INFRACCION = (0, 0, 255)
COLOR_LEGAL = (0, 200, 0)
COLOR_PEATON = (255, 160, 0)
COLOR_NEUTRO = (170, 170, 170)
COLOR_RAYADO = (255, 255, 255)
COLOR_ZONA = (0, 215, 255)
COLOR_COMPUERTA = (255, 255, 0)
FONT = cv2.FONT_HERSHEY_SIMPLEX


class _FfmpegWriter:
    def __init__(self, path: Path, w: int, h: int, fps: float, crf: int, preset: str) -> None:
        exe = shutil.which("ffmpeg")
        if exe is None:
            raise RuntimeError("ffmpeg no disponible")
        cmd = [
            exe, "-y", "-loglevel", "error",
            "-f", "rawvideo", "-vcodec", "rawvideo", "-pix_fmt", "bgr24",
            "-s", f"{w}x{h}", "-r", f"{fps:.4f}", "-i", "-",
            "-an", "-c:v", "libx264", "-preset", preset, "-crf", str(crf),
            "-pix_fmt", "yuv420p", "-movflags", "+faststart", str(path),
        ]
        self.proc = subprocess.Popen(cmd, stdin=subprocess.PIPE)

    def write(self, frame: np.ndarray) -> None:
        assert self.proc.stdin is not None
        self.proc.stdin.write(np.ascontiguousarray(frame).tobytes())

    def close(self) -> None:
        if self.proc.stdin is not None:
            self.proc.stdin.close()
        rc = self.proc.wait()
        if rc != 0:
            raise RuntimeError(f"ffmpeg termino con codigo {rc}")


class _CvWriter:
    def __init__(self, path: Path, w: int, h: int, fps: float) -> None:
        self.writer = cv2.VideoWriter(str(path), cv2.VideoWriter_fourcc(*"mp4v"), fps, (w, h))

    def write(self, frame: np.ndarray) -> None:
        self.writer.write(frame)

    def close(self) -> None:
        self.writer.release()


def _poly(points: np.ndarray, sx: float, sy: float) -> np.ndarray:
    arr = points.reshape(-1, 2).astype(np.float32).copy()
    arr[:, 0] *= sx
    arr[:, 1] *= sy
    return arr.round().astype(np.int32).reshape(-1, 1, 2)


def _label(img: np.ndarray, text: str, org: Tuple[int, int], color: Tuple[int, int, int], scale: float = 0.4) -> None:
    (tw, th), _ = cv2.getTextSize(text, FONT, scale, 1)
    x, y = org
    y = max(th + 2, y)
    cv2.rectangle(img, (x, y - th - 3), (x + tw + 2, y + 1), color, -1)
    cv2.putText(img, text, (x + 1, y - 1), FONT, scale, (0, 0, 0), 1, cv2.LINE_AA)


def render_audit_video(
    video_path: str | Path,
    data: TracksData,
    result: CountResult,
    geom: SceneGeometry,
    cfg: Dict[str, Any],
    out_path: str | Path,
    fps: float,
    stride: int,
    forzar_opencv: bool = False,
) -> Path:
    rcfg = cfg.get("render", {})
    out_w = int(rcfg.get("ancho", 960)) // 2 * 2
    out_h = int(rcfg.get("alto", 544)) // 2 * 2
    crf = int(rcfg.get("crf", 28))
    preset = str(rcfg.get("preset", "veryfast"))
    out_fps = max(1.0, fps / max(1, stride))
    out_path = Path(out_path)
    out_path.parent.mkdir(parents=True, exist_ok=True)

    targets = sorted(data.frame_dets.keys())
    if not targets:
        raise RuntimeError("No hay detecciones por frame para renderizar (load_tracks con keep_frame_dets=True)")

    writer: Any = None
    if not forzar_opencv:
        try:
            writer = _FfmpegWriter(out_path, out_w, out_h, out_fps, crf, preset)
        except Exception as exc:
            print(f"[render] ffmpeg no disponible ({exc}); usando OpenCV mp4v")
    if writer is None:
        writer = _CvWriter(out_path, out_w, out_h, out_fps)

    sx = out_w / float(geom.width)
    sy = out_h / float(geom.height)
    linea = _poly(geom.linea_detencion, sx, sy)
    rayado = _poly(geom.rayado, sx, sy)
    zona = _poly(geom.zona_peatonal, sx, sy)
    gy0, gy1 = polygon_y_range_at(geom.zona_peatonal, geom.compuerta_x)
    gate = ((int(geom.compuerta_x * sx), int(gy0 * sy)), (int(geom.compuerta_x * sx), int(gy1 * sy)))
    rx1, ry1, rx2, ry2 = geom.semaforo_roi
    roi = ((int(rx1 * sx), int(ry1 * sy)), (int(rx2 * sx), int(ry2 * sy)))

    events = sorted(result.events, key=lambda e: e["timestamp_s"])
    ev_times = [float(e["timestamp_s"]) for e in events]
    cumulative: List[Dict[str, int]] = []
    running = {"carros": 0, "motos": 0, "autobuses": 0, "personas": 0, "infracciones": 0}
    cat_key = {"carro": "carros", "moto": "motos", "autobus": "autobuses", "peaton": "personas"}
    for e in events:
        running = dict(running)
        k = cat_key.get(e["categoria"])
        if k:
            running[k] += 1
        if e["infraccion"] == "si":
            running["infracciones"] += 1
        cumulative.append(running)
    zero = {"carros": 0, "motos": 0, "autobuses": 0, "personas": 0, "infracciones": 0}

    cap = cv2.VideoCapture(str(video_path))
    if not cap.isOpened():
        writer.close()
        raise RuntimeError(f"No se pudo abrir el video para renderizar: {video_path}")

    frame_idx = 0
    ti = 0
    written = 0
    try:
        while ti < len(targets):
            target = targets[ti]
            if frame_idx < target:
                if not cap.grab():
                    break
                frame_idx += 1
                continue
            ok, frame = cap.read()
            if not ok:
                break
            if frame_idx != target:
                frame_idx += 1
                continue
            t = frame_idx / fps
            vis = cv2.resize(frame, (out_w, out_h), interpolation=cv2.INTER_AREA)
            estado = result.light.at(t)
            _draw_scene(vis, linea, rayado, zona, gate, roi, estado)
            _draw_detections(vis, data.frame_dets.get(target, []), result.track_status, sx, sy)
            n = bisect.bisect_right(ev_times, t)
            counts = cumulative[n - 1] if n > 0 else zero
            recent = events[max(0, n - 3):n]
            _draw_panel(vis, t, estado, counts, recent)
            writer.write(vis)
            written += 1
            ti += 1
            frame_idx += 1
    finally:
        cap.release()
        writer.close()
    print(f"[render] {written} frames escritos en {out_path} ({out_w}x{out_h} @ {out_fps:.2f} fps)")
    return out_path


def _draw_scene(vis, linea, rayado, zona, gate, roi, estado: str) -> None:
    cv2.polylines(vis, [zona], True, COLOR_ZONA, 1, cv2.LINE_AA)
    cv2.polylines(vis, [rayado], True, COLOR_RAYADO, 1, cv2.LINE_AA)
    color_linea = COLOR_INFRACCION if estado == VERDE else COLOR_LEGAL
    cv2.polylines(vis, [linea], False, color_linea, 2, cv2.LINE_AA)
    cv2.line(vis, gate[0], gate[1], COLOR_COMPUERTA, 1, cv2.LINE_AA)
    color_sem = (0, 220, 0) if estado == VERDE else (0, 0, 230)
    cv2.rectangle(vis, roi[0], roi[1], color_sem, 2)
    txt = "PEATONAL VERDE" if estado == VERDE else "PEATONAL ROJO"
    _label(vis, txt, (roi[0][0], roi[1][1] + 16), color_sem, 0.45)


def _draw_detections(vis, dets: List[list], status: Dict[int, Dict[str, Any]], sx: float, sy: float) -> None:
    for d in dets:
        if len(d) < 7:
            continue
        tid, cat = int(d[0]), str(d[1])
        x1, y1, x2, y2 = int(d[3] * sx), int(d[4] * sy), int(d[5] * sx), int(d[6] * sy)
        st = status.get(tid)
        if st is not None and st.get("contado", True):
            if st["infr"]:
                color = COLOR_INFRACCION
            elif st["cat"] == "peaton":
                color = COLOR_PEATON
            else:
                color = COLOR_LEGAL
            thick = 2
            text = f"{st['chain']} {st['cat']}" + (" INFR" if st["infr"] else "")
        else:
            color = COLOR_NEUTRO
            thick = 1
            text = f"{tid} {cat}"
        cv2.rectangle(vis, (x1, y1), (x2, y2), color, thick)
        _label(vis, text, (x1, y1 - 2), color, 0.35)


def _draw_panel(vis, t: float, estado: str, counts: Dict[str, int], recent: List[Dict[str, Any]]) -> None:
    w = vis.shape[1]
    pw, ph = 250, 232
    x0, y0 = w - pw - 8, 8
    sub = vis[y0:y0 + ph, x0:x0 + pw]
    vis[y0:y0 + ph, x0:x0 + pw] = cv2.addWeighted(np.zeros_like(sub), 0.6, sub, 0.4, 0)
    lines = [
        ("AUDITORIA VIAL v6", (255, 255, 255)),
        (f"Tiempo {format_mmss(t)}", (255, 255, 255)),
        ("Semaforo peatonal: " + ("VERDE" if estado == VERDE else "ROJO"), (0, 230, 0) if estado == VERDE else (0, 0, 255)),
        (f"Carros: {counts['carros']}", (255, 255, 255)),
        (f"Motos: {counts['motos']}", (255, 255, 255)),
        (f"Autobuses: {counts['autobuses']}", (255, 255, 255)),
        (f"Personas: {counts['personas']}", (255, 255, 255)),
        (f"Infracciones: {counts['infracciones']}", (0, 0, 255)),
    ]
    y = y0 + 20
    for text, color in lines:
        cv2.putText(vis, text, (x0 + 8, y), FONT, 0.5, color, 1, cv2.LINE_AA)
        y += 20
    for e in reversed(recent):
        txt = f"{e['timestamp']} {e['categoria']} #{e['id_seguimiento']} {e['evento']}"
        color = (0, 0, 255) if e["infraccion"] == "si" else (200, 200, 200)
        cv2.putText(vis, txt[:40], (x0 + 8, y), FONT, 0.35, color, 1, cv2.LINE_AA)
        y += 14
````

### Archivo: `src/pipeline.py`

````python
"""Orquestador v6 del Sistema Autonomo de Auditoria Vial (Hackaton Venezuela INNOVA 2026).

Etapas:
  1. src.stage1_tracking : YOLO + tracker -> tracks.jsonl (en la carpeta de checkpoints, reanudable).
  2. src.counting        : conteo offline con reglas del reto -> eventos.
  3. src.render          : video_auditado.mp4 (960x544) con cajas, IDs, semaforo y contadores.
  Al final se escriben reporte_vial.csv, salida.json y resumen_ejecutivo.json y se validan.

Uso tipico (Colab):
  python3 -m src.pipeline --video /content/lote/video.mp4 --config config/interseccion_default.json \
      --output-dir /content/auditoria-vial-innova2026 --checkpoint-dir /content/drive/MyDrive/innova2026_ckpt

Recontar sin volver a correr YOLO (tras cambiar parametros de conteo en el JSON):
  python3 -m src.pipeline ... --solo-conteo
"""

from __future__ import annotations

import argparse
import json
import os
from pathlib import Path
from typing import Any, Callable, Dict, Optional

from src.config_loader import build_scene_geometry, describe_config, load_config
from src.counting import CountResult, build_class_resolver, count_from_tracks, load_tracks
from src.outputs import (
    build_resumen,
    build_salida,
    now_vet_iso,
    resolve_repo_and_commit,
    write_json,
    write_reporte_csv,
)
from src.stage1_tracking import Stage1Runner, load_stage1_state, stage1_fingerprint
from src.validator import validate_outputs

EVENTOS_FILENAME = "eventos_v6.json"


def _build_openrouter(cfg: Dict[str, Any]):
    """Crea (cliente, optimizador) de OpenRouter si hay API key y esta habilitado; si no, (None, None)."""
    or_cfg = cfg.get("openrouter", {})
    if not or_cfg.get("habilitado", True) or not os.getenv("OPENROUTER_API_KEY", "").strip():
        return None, None
    try:
        from src.decision_optimizer import DecisionOptimizer
        from src.openrouter_client import OpenRouterClient
    except Exception as exc:
        print(f"[openrouter] No disponible ({exc}); se continua solo con YOLO.")
        return None, None
    client = OpenRouterClient(
        decision_model=or_cfg.get("decision_model", "microsoft/microsoft-decision-1.1"),
        fallback_vlm_model=or_cfg.get("fallback_vlm_model", "google/gemini-2.5-flash"),
        max_calls=int(or_cfg.get("max_llamadas_api_por_video", 120)),
        timeout_s=int(or_cfg.get("timeout_segundos", 15)),
        max_retries=int(or_cfg.get("max_reintentos", 2)),
        enabled=bool(or_cfg.get("habilitado", True)),
        app_title=os.getenv("OPENROUTER_APP_TITLE", "Auditoria-Vial-INNOVA-2026").strip(),
        http_referer=os.getenv("OPENROUTER_HTTP_REFERER", "https://gitlab.com/hackathon-ia").strip().removesuffix(".git"),
    )
    if not client.enabled:
        return None, None
    optimizer = DecisionOptimizer(
        client=client,
        accept_threshold=float(or_cfg.get("umbral_aceptar_infraccion", 0.65)),
        reject_threshold=float(or_cfg.get("umbral_rechazar_infraccion", 0.35)),
        yolo_bypass_conf=float(or_cfg.get("umbral_confianza_yolo_sin_api", 0.72)),
        use_vlm_fallback=bool(or_cfg.get("usar_fallback_vlm_en_zona_gris", False)),
    )
    return client, optimizer


def _openrouter_stats(client: Any) -> Dict[str, Any]:
    if client is None:
        return {"habilitado": False}
    s = client.stats
    return {
        "habilitado": True,
        "decision_model": client.decision_model,
        "decision_calls": s.decision_calls,
        "vlm_fallback_calls": s.vlm_fallback_calls,
        "cache_hits": s.cache_hits,
        "errors": s.errors,
        "total_latency_s": round(s.total_latency_s, 3),
    }


def run_pipeline(
    video_path: str | Path,
    cfg: Dict[str, Any],
    output_dir: str | Path,
    checkpoint_dir: str | Path,
    repo: Optional[str] = None,
    commit: Optional[str] = None,
    resume: bool = True,
    solo_conteo: bool = False,
    skip_render: bool = False,
    max_frames: Optional[int] = None,
    tracker_factory: Optional[Callable[[], Any]] = None,
    use_openrouter: bool = True,
) -> Dict[str, Any]:
    output_dir = Path(output_dir)
    output_dir.mkdir(parents=True, exist_ok=True)
    ckpt_dir = Path(checkpoint_dir)
    for line in describe_config(cfg):
        print(f"[config] {line}")

    # ---------------- Etapa 1 ----------------
    if solo_conteo:
        meta = load_stage1_state(ckpt_dir)
        if meta is None or not meta.get("completed"):
            raise RuntimeError("--solo-conteo requiere una etapa 1 completa en la carpeta de checkpoints.")
        if meta.get("huella_config") != stage1_fingerprint(cfg):
            raise RuntimeError(
                "Cambiaste parametros de tracking o del semaforo (ROI, HSV, cabezales) despues de la etapa 1, "
                "y tracks.jsonl tiene grabados los valores viejos. Corre sin --solo-conteo para rehacerla."
            )
        meta["tracks_path"] = str(ckpt_dir / "tracks.jsonl")
    else:
        meta = Stage1Runner(cfg, ckpt_dir, tracker_factory=tracker_factory).run(
            video_path, resume=resume, max_frames=max_frames
        )
        if not meta.get("completed"):
            print("[pipeline] Etapa 1 pausada. Relanza el mismo comando para continuar desde el checkpoint.")
            return {"status": "etapa1_incompleta", "last_frame": meta.get("last_frame")}

    width, height = int(meta["width"]), int(meta["height"])
    fps, stride = float(meta["fps"]), int(meta["stride"])
    geom = build_scene_geometry(cfg, width, height)

    # ---------------- Etapa 2 ----------------
    data = load_tracks(meta["tracks_path"], keep_frame_dets=not skip_render)
    client, optimizer = _build_openrouter(cfg) if use_openrouter else (None, None)
    resolver = build_class_resolver(video_path, optimizer) if optimizer is not None else None
    result: CountResult = count_from_tracks(data, cfg, geom, class_resolver=resolver)
    print(f"[conteo] {json.dumps(result.counts, ensure_ascii=False)}")
    print(f"[conteo] diagnostico: {json.dumps(result.stats, ensure_ascii=False)}")
    write_json({"cuentas": result.counts, "eventos": result.events}, ckpt_dir / EVENTOS_FILENAME)

    csv_path = write_reporte_csv(result.events, output_dir / "reporte_vial.csv")

    # ---------------- Etapa 3 ----------------
    video_out = output_dir / "video_auditado.mp4"
    if not skip_render:
        from src.render import render_audit_video

        try:
            render_audit_video(video_path, data, result, geom, cfg, video_out, fps=fps, stride=stride)
        except Exception as exc:
            print(f"[render] Fallo el render con ffmpeg ({exc}); se reintenta con OpenCV mp4v.")
            render_audit_video(video_path, data, result, geom, cfg, video_out, fps=fps, stride=stride,
                               forzar_opencv=True)
    elif not video_out.exists():
        print("[pipeline] AVISO: --skip-render y no existe video_auditado.mp4 (es entregable obligatorio).")

    # ---------------- Entregables ----------------
    repo_name, commit_hash = resolve_repo_and_commit(repo, commit)
    fin_iso = now_vet_iso()
    salida = build_salida(repo_name, commit_hash, meta["inicio"], fin_iso, meta["video_name"], result.counts)
    salida_path = write_json(salida, output_dir / "salida.json")
    resumen = build_resumen(result.events, result.counts, result.stats, result.light.runs(), _openrouter_stats(client))
    write_json(resumen, output_dir / "resumen_ejecutivo.json")

    ok, errs = validate_outputs(salida_path, csv_path)
    if not ok:
        raise RuntimeError(f"Salidas incoherentes: {errs}")
    print("[pipeline] VALIDACION OK: salida.json y reporte_vial.csv coherentes.")
    return salida


def main() -> None:
    parser = argparse.ArgumentParser(description="Pipeline v6 de Auditoria Vial (INNOVA 2026)")
    parser.add_argument("--video", required=True, help="Ruta a lote/video.mp4")
    parser.add_argument("--config", default="config/interseccion_default.json")
    parser.add_argument("--output-dir", default=".", help="Donde escribir salida.json, reporte_vial.csv y video_auditado.mp4")
    parser.add_argument("--checkpoint-dir", default="checkpoints", help="Carpeta persistente (Drive) para tracks.jsonl y estado")
    parser.add_argument("--repo", default=None, help="Ruta del repositorio GitLab (grupo/subgrupo/proyecto)")
    parser.add_argument("--commit", default=None, help="Hash del commit congelado")
    parser.add_argument("--no-resume", action="store_true", help="Ignorar checkpoints y empezar desde el frame 0")
    parser.add_argument("--solo-conteo", action="store_true", help="No correr YOLO: recontar desde tracks.jsonl existente")
    parser.add_argument("--skip-render", action="store_true", help="No regenerar video_auditado.mp4")
    parser.add_argument("--sin-openrouter", action="store_true", help="No consultar el modelo de decision")
    parser.add_argument("--max-frames", type=int, default=None, help="Solo pruebas: detener la etapa 1 tras N frames")
    args = parser.parse_args()

    cfg = load_config(args.config)
    result = run_pipeline(
        video_path=args.video,
        cfg=cfg,
        output_dir=args.output_dir,
        checkpoint_dir=args.checkpoint_dir,
        repo=args.repo,
        commit=args.commit,
        resume=not args.no_resume,
        solo_conteo=args.solo_conteo,
        skip_render=args.skip_render,
        max_frames=args.max_frames,
        use_openrouter=not args.sin_openrouter,
    )
    print(json.dumps(result, ensure_ascii=False, indent=2))


if __name__ == "__main__":
    main()
````

## Prompt 7: Herramientas y pruebas

Copia desde aqui hasta el final de esta seccion:

````text
PROMPT 7 de 9. Crea o reemplaza estos archivos con el contenido EXACTO de cada bloque (sin cambiar ni un caracter). Cuando termines, responde solo con la lista de rutas creadas y espera el siguiente prompt.
````

### Archivo: `tools/calibrar_roi.py`

````python
"""Verificacion visual de la geometria v6 y lectura del semaforo sobre el video real.

Genera una imagen con: rejilla 0.05, linea de detencion, rayado (y su banda ampliada), zona
peatonal, compuerta central y ROI del semaforo. Ademas imprime la lectura cruda del semaforo en
varios instantes para confirmar que el cabezal correcto esta dentro del ROI.

Uso:
  python3 -m tools.calibrar_roi --video /content/lote/video.mp4 \
      --config config/interseccion_default.json --out /content/calibracion_preview.jpg
"""

from __future__ import annotations

import argparse

import cv2
import numpy as np

from src.config_loader import build_scene_geometry, load_config
from src.geometry import polygon_y_range_at
from src.traffic_light import PedestrianLightReader


def _grid(img: np.ndarray, step: float = 0.05) -> None:
    h, w = img.shape[:2]
    k = 0
    v = 0.0
    while v <= 1.0001:
        x = int(round(v * w))
        y = int(round(v * h))
        strong = k % 2 == 0
        color = (0, 255, 255) if strong else (0, 140, 140)
        cv2.line(img, (x, 0), (x, h), color, 1)
        cv2.line(img, (0, y), (w, y), color, 1)
        if strong:
            cv2.putText(img, f"{v:.1f}", (x + 2, 14), cv2.FONT_HERSHEY_SIMPLEX, 0.45, (0, 255, 255), 1)
            cv2.putText(img, f"{v:.1f}", (2, y - 2), cv2.FONT_HERSHEY_SIMPLEX, 0.45, (0, 255, 255), 1)
        k += 1
        v += step


def main() -> None:
    parser = argparse.ArgumentParser(description="Previsualiza la geometria v6 sobre un frame del video")
    parser.add_argument("--video", required=True)
    parser.add_argument("--config", default="config/interseccion_default.json")
    parser.add_argument("--out", default="calibracion_preview.jpg")
    parser.add_argument("--sec", type=float, default=5.0, help="Segundo del video a usar como fondo")
    parser.add_argument("--muestras-semaforo", type=int, default=16)
    parser.add_argument("--paso-s", type=float, default=10.0)
    args = parser.parse_args()

    cfg = load_config(args.config)
    cap = cv2.VideoCapture(args.video)
    if not cap.isOpened():
        raise SystemExit(f"No se pudo abrir {args.video}")
    fps = float(cap.get(cv2.CAP_PROP_FPS) or 30.0)
    w = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
    h = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
    n = int(cap.get(cv2.CAP_PROP_FRAME_COUNT))
    print(f"Video: {w}x{h} @ {fps:.2f} fps, {n} frames ({n / max(fps, 1e-6) / 60:.1f} min)")

    geom = build_scene_geometry(cfg, w, h)
    reader = PedestrianLightReader(geom.semaforo_roi, geom.semaforo_split_x, cfg["semaforo"])

    cap.set(cv2.CAP_PROP_POS_FRAMES, int(args.sec * fps))
    ok, frame = cap.read()
    if not ok:
        raise SystemExit("No se pudo leer el frame de fondo")

    vis = frame.copy()
    _grid(vis)
    band = int(float(cfg["conteo"]["peatones"].get("margen_rayado_rel", 0.03)) * h)
    cv2.polylines(vis, [geom.zona_peatonal.astype(np.int32).reshape(-1, 1, 2)], True, (0, 215, 255), 2)
    cv2.polylines(vis, [geom.rayado.astype(np.int32).reshape(-1, 1, 2)], True, (255, 255, 255), 2)
    if band > 0:
        shifted_up = geom.rayado.copy()
        shifted_up[:, 1] -= band
        cv2.polylines(vis, [shifted_up.astype(np.int32).reshape(-1, 1, 2)], True, (200, 200, 200), 1)
    cv2.polylines(vis, [geom.linea_detencion.astype(np.int32).reshape(-1, 1, 2)], False, (0, 0, 255), 3)
    gy0, gy1 = polygon_y_range_at(geom.zona_peatonal, geom.compuerta_x)
    cv2.line(vis, (int(geom.compuerta_x), int(gy0)), (int(geom.compuerta_x), int(gy1)), (255, 255, 0), 2)
    x1, y1, x2, y2 = geom.semaforo_roi
    cv2.rectangle(vis, (x1, y1), (x2, y2), (255, 0, 255), 2)
    sx = int(geom.semaforo_split_x)
    cv2.line(vis, (sx, y1), (sx, y2), (255, 0, 255), 1)
    leyenda = [
        ("ROJO: linea de detencion (vehiculos cuentan al cruzarla hacia abajo)", (0, 0, 255)),
        ("BLANCO: rayado peatonal | GRIS: banda ampliada", (255, 255, 255)),
        ("AMARILLO: zona peatonal (~12 m) | CIAN: compuerta de conteo", (0, 215, 255)),
        ("MAGENTA: ROI semaforo (debe contener ambos cabezales)", (255, 0, 255)),
    ]
    for i, (txt, col) in enumerate(leyenda):
        cv2.putText(vis, txt, (20, h - 20 - 24 * (len(leyenda) - 1 - i)), cv2.FONT_HERSHEY_SIMPLEX, 0.6, col, 2)
    cv2.imwrite(args.out, vis)
    zoom = frame[max(0, y1 - 40):min(h, y2 + 40), max(0, x1 - 40):min(w, x2 + 40)]
    if zoom.size:
        zoom = cv2.resize(zoom, None, fx=4, fy=4, interpolation=cv2.INTER_NEAREST)
        zoom_path = args.out.rsplit(".", 1)[0] + "_semaforo.jpg"
        cv2.imwrite(zoom_path, zoom)
        print(f"Zoom del semaforo: {zoom_path}")
    print(f"Imagen de calibracion: {args.out}")

    print("\nLectura cruda del semaforo peatonal (verde = vehiculos deben detenerse):")
    for i in range(args.muestras_semaforo):
        t = i * args.paso_s
        f = int(t * fps)
        if n > 0 and f >= n:
            break
        cap.set(cv2.CAP_PROP_POS_FRAMES, f)
        ok, fr = cap.read()
        if not ok:
            break
        r = reader.read(fr)
        print(f"  t={t:6.1f}s  estado={r.label:6s} conf={r.conf:.2f}  px_verde={r.px_verde:4d} px_rojo={r.px_rojo:4d}")
    cap.release()


if __name__ == "__main__":
    main()
````

### Archivo: `tools/variantes.py`

````python
"""Compara variantes de interpretacion sobre el MISMO tracks.jsonl (sin volver a correr YOLO).

Sirve para decidir, con el evaluador de practica, que parametros de conteo dan mejor puntaje.
No escribe entregables ni llama a OpenRouter: solo imprime una tabla de cuentas por variante.
Para aplicar una variante: edita config/interseccion_default.json y ejecuta src.pipeline --solo-conteo.

Uso:
  python3 -m tools.variantes --config config/interseccion_default.json \
      --checkpoint-dir /content/drive/MyDrive/innova2026_ckpt
  python3 -m tools.variantes ... --variantes-json mis_variantes.json
    (formato: {"nombre": {"conteo.vehiculos.margen_aguas_abajo": 0.02, ...}, ...})
"""

from __future__ import annotations

import argparse
import json
from pathlib import Path

from src.config_loader import apply_overrides, build_scene_geometry, load_config
from src.counting import count_from_tracks, load_tracks
from src.stage1_tracking import load_stage1_state, stage1_fingerprint

VARIANTES_BASE = {
    "base": {},
    "abajo_0.020": {"conteo.vehiculos.margen_aguas_abajo": 0.020},
    "abajo_0.050": {"conteo.vehiculos.margen_aguas_abajo": 0.050},
    "camion_aparte": {"conteo.vehiculos.camion_como": "camion"},
    "sin_stitching": {"conteo.stitching.habilitado": False},
    "rayado_estricto": {"conteo.peatones.margen_rayado_rel": 0.0},
    "rayado_amplio": {"conteo.peatones.margen_rayado_rel": 0.06},
    "luz_peaton_en_compuerta": {"conteo.peatones.lookback_semaforo_s": 0.0},
    "peaton_min_span_0.15": {"conteo.peatones.min_span_x": 0.15},
}


def main() -> None:
    parser = argparse.ArgumentParser(description="Tabla de cuentas por variante de parametros")
    parser.add_argument("--config", default="config/interseccion_default.json")
    parser.add_argument("--checkpoint-dir", required=True)
    parser.add_argument("--variantes-json", default=None)
    args = parser.parse_args()

    cfg = load_config(args.config)
    meta = load_stage1_state(args.checkpoint_dir)
    if meta is None or not meta.get("completed"):
        raise SystemExit("La etapa 1 no esta completa en esa carpeta de checkpoints.")
    if meta.get("huella_config") != stage1_fingerprint(cfg):
        print("AVISO: la config de tracking o del semaforo cambio despues de la etapa 1; el estado del "
              "semaforo en esta tabla es el de la corrida anterior. Rehaz la etapa 1 (celda 5) para aplicarlo.")
    data = load_tracks(Path(args.checkpoint_dir) / "tracks.jsonl", keep_frame_dets=False)

    variantes = dict(VARIANTES_BASE)
    if args.variantes_json:
        variantes = json.loads(Path(args.variantes_json).read_text(encoding="utf-8"))

    header = f"{'variante':28s} {'carros':>7s} {'motos':>6s} {'buses':>6s} {'personas':>9s} {'infracc':>8s}"
    print(header)
    print("-" * len(header))
    for name, overrides in variantes.items():
        vcfg = apply_overrides(cfg, overrides)
        geom = build_scene_geometry(vcfg, int(meta["width"]), int(meta["height"]))
        res = count_from_tracks(data, vcfg, geom, class_resolver=None)
        c = res.counts
        print(
            f"{name:28s} {c['carros']:7d} {c['motos']:6d} {c['autobuses']:6d} {c['personas']:9d} {c['infracciones']:8d}"
        )


if __name__ == "__main__":
    main()
````

### Archivo: `tools/probar_openrouter.py`

````python
"""Prueba rapida (1 consulta, ~0.00002 USD) del modelo de decision de OpenRouter con un recorte real.

Confirma que OPENROUTER_API_KEY funciona y que el recorte cumple el minimo de 280 px por lado.
En el video de practica, a los 70 s la caja por defecto contiene el bus blanco: deberia salir "autobus".

Uso:
  python3 -m tools.probar_openrouter --video /content/lote/video.mp4
  python3 -m tools.probar_openrouter --video ... --sec 120 --caja 0.80 0.48 1.0 0.74
"""

from __future__ import annotations

import argparse

import cv2

from src.config_loader import load_config
from src.counting import letterbox_square
from src.pipeline import _build_openrouter, _openrouter_stats


def main() -> None:
    parser = argparse.ArgumentParser(description="Prueba la API de decisiones con un recorte del video")
    parser.add_argument("--video", required=True)
    parser.add_argument("--config", default="config/interseccion_default.json")
    parser.add_argument("--sec", type=float, default=70.0)
    parser.add_argument("--caja", type=float, nargs=4, default=[0.57, 0.39, 0.82, 0.67],
                        help="x1 y1 x2 y2 normalizados (0-1) del vehiculo a clasificar")
    parser.add_argument("--out", default="prueba_openrouter_recorte.jpg")
    args = parser.parse_args()

    cfg = load_config(args.config)
    client, optimizer = _build_openrouter(cfg)
    if optimizer is None:
        raise SystemExit("OpenRouter deshabilitado o sin OPENROUTER_API_KEY (revisa Colab Secrets).")

    cap = cv2.VideoCapture(args.video)
    fps = float(cap.get(cv2.CAP_PROP_FPS) or 30.0)
    cap.set(cv2.CAP_PROP_POS_FRAMES, int(args.sec * fps))
    ok, frame = cap.read()
    cap.release()
    if not ok:
        raise SystemExit("No se pudo leer el frame pedido.")

    h, w = frame.shape[:2]
    x1, y1, x2, y2 = args.caja
    crop = frame[int(y1 * h):int(y2 * h), int(x1 * w):int(x2 * w)]
    if crop.size == 0:
        raise SystemExit("La caja esta vacia: revisa --caja.")
    lienzo = letterbox_square(crop, 384)
    cv2.imwrite(args.out, lienzo)

    cat, prob, fuente = optimizer.disambiguate_vehicle_class(
        crop_bgr=lienzo, yolo_class="camion", yolo_conf=0.5, class_oscillating=True
    )
    print(f"Recorte guardado en {args.out} ({lienzo.shape[1]}x{lienzo.shape[0]})")
    print(f"Respuesta: categoria={cat} prob={prob:.3f} fuente={fuente}")
    print(f"Estadisticas: {_openrouter_stats(client)}")
    if fuente != "decision_1_1":
        print("AVISO: la API no respondio (fuente=yolo). Revisa la clave, el saldo o la conexion.")


if __name__ == "__main__":
    main()
````

### Archivo: `tests/test_end_to_end.py`

````python
"""Pruebas v6 (sin GPU ni API). Ejecutar con:  python3 -m pytest -q tests
o sin pytest:                               python3 -m tests.test_end_to_end
"""

from __future__ import annotations

import json
import tempfile
from pathlib import Path
from typing import List

import cv2
import numpy as np

from src.config_loader import apply_overrides, build_scene_geometry, load_config
from src.counting import count_from_tracks, load_tracks
from src.outputs import build_salida, counts_from_events, write_json, write_reporte_csv
from src.pipeline import run_pipeline
from src.tracker import Detection
from src.traffic_light import smooth_light_labels
from src.validator import validate_outputs

REPO = Path(__file__).resolve().parents[1]
CONFIG = REPO / "config" / "interseccion_default.json"
W, H = 1920, 1088
FPS_EFECTIVO = 15.0  # 30 fps con stride 2


def _lin(t: float, t0: float, t1: float, a: float, b: float) -> float:
    return a + (t - t0) / (t1 - t0) * (b - a)


def _jitter(t: float):
    # Carro detenido sobre la linea; un frame con la caja "estirada" por un peaton delante
    return (0.90, 0.78 if 6.0 <= t <= 6.07 else 0.736)


OBJETOS = [
    # tid, categoria, t0, t1, trayectoria(t)->(x_pie, y_pie) normalizada, tamano (w, h) normalizado
    (1, "carro", 25.0, 30.0, lambda t: (0.62, _lin(t, 25, 30, 0.60, 0.95)), (0.10, 0.12)),  # legal (rojo peatonal)
    (2, "moto", 45.0, 48.0, lambda t: (0.55, _lin(t, 45, 48, 0.60, 0.95)), (0.03, 0.08)),  # infraccion (verde)
    (3, "peaton", 50.0, 52.0, lambda t: (_lin(t, 50, 52, 0.80, 0.30), 0.79), (0.03, 0.09)),  # jinete -> no cuenta
    (4, "moto", 50.0, 52.0, lambda t: (_lin(t, 50, 52, 0.80, 0.30), 0.80), (0.06, 0.06)),  # nunca aguas arriba
    (5, "peaton", 5.0, 15.0, lambda t: (_lin(t, 5, 15, 0.20, 0.80), 0.767), (0.025, 0.12)),  # rayado, verde
    (6, "peaton", 25.0, 35.0, lambda t: (_lin(t, 25, 35, 0.80, 0.20), 0.69), (0.025, 0.12)),  # fuera del rayado
    (7, "peaton", 22.0, 32.0, lambda t: (_lin(t, 22, 32, 0.25, 0.75), 0.767), (0.025, 0.12)),  # rayado, rojo
    (8, "carro", 5.0, 9.0, _jitter, (0.09, 0.10)),  # detenido con parpadeo -> no cuenta
    (9, "carro", 50.0, 53.0, lambda t: (0.75, _lin(t, 50, 53, 0.60, 0.735)), (0.10, 0.12)),  # fragmento A
    (10, "carro", 53.4, 56.0, lambda t: (0.75, _lin(t, 53.4, 56, 0.745, 0.95)), (0.10, 0.12)),  # fragmento B
    (11, "autobus", 29.5, 34.0, lambda t: (0.60, _lin(t, 29.5, 34, 0.58, 0.98)), (0.20, 0.30)),
    (12, "camion", 30.0, 34.0, lambda t: (0.605, _lin(t, 29.5, 34, 0.58, 0.98)), (0.20, 0.30)),  # duplicado del bus
]
ESPERADO = {"carros": 2, "motos": 1, "autobuses": 1, "personas": 3, "infracciones": 4}


def _luz(t: float) -> str:
    if 9.9 < t < 10.1:
        return "rojo"  # parpadeo espurio que el suavizado debe eliminar
    if 30.0 <= t < 30.3:
        return "?"  # oclusion
    if t < 20.0:
        return "verde"
    if t < 40.0:
        return "rojo"
    return "verde"


def _escribir_tracks_sinteticos(path: Path) -> None:
    lines: List[str] = []
    for i in range(int(60 * FPS_EFECTIVO)):
        t = i / FPS_EFECTIVO
        dets = []
        for tid, cat, t0, t1, tray, (bw, bh) in OBJETOS:
            if t0 - 1e-9 <= t <= t1 + 1e-9:
                fx, fy = tray(t)
                dets.append([tid, cat, 0.8, (fx - bw / 2) * W, (fy - bh) * H, (fx + bw / 2) * W, fy * H])
        lines.append(json.dumps({"f": 2 * i, "t": round(t, 3), "l": _luz(t), "lc": 0.9, "d": dets}))
    path.write_text("\n".join(lines) + "\n", encoding="utf-8")


def test_suavizado_semaforo() -> None:
    times = [i * 0.1 for i in range(100)]
    labels = ["verde"] * 40 + ["rojo"] * 2 + ["verde"] * 8 + ["?"] * 5 + ["rojo"] * 45
    out = smooth_light_labels(times, labels, min_segment_s=2.5)
    assert out[:50] == ["verde"] * 50  # el parpadeo de 0.2 s desaparece
    assert out[50:55] == ["verde"] * 5  # '?' mantiene el estado anterior
    assert out[55:] == ["rojo"] * 45


def test_lienzo_api_minimo_280() -> None:
    from src.counting import letterbox_square

    for h, w in ((60, 90), (255, 340), (700, 1200), (400, 120)):
        out = letterbox_square(np.zeros((h, w, 3), dtype=np.uint8), 384)
        assert out.shape == (384, 384, 3)  # la API rechaza lados < 280 px


def test_huella_etapa1() -> None:
    from src.stage1_tracking import stage1_fingerprint

    cfg = load_config(CONFIG)
    base = stage1_fingerprint(cfg)
    # Cambios que solo afectan al conteo NO invalidan tracks.jsonl
    assert stage1_fingerprint(apply_overrides(cfg, {"conteo.vehiculos.margen_aguas_abajo": 0.05})) == base
    assert stage1_fingerprint(apply_overrides(cfg, {"semaforo.min_segmento_s": 4.0})) == base
    assert stage1_fingerprint(apply_overrides(cfg, {"tracking.flush_cada_frames": 7})) == base
    # Cambios que alteran lo grabado en la etapa 1 SI la invalidan
    assert stage1_fingerprint(apply_overrides(cfg, {"zonas.semaforo_busqueda_roi": [0.07, 0.22, 0.16, 0.35]})) != base
    assert stage1_fingerprint(apply_overrides(cfg, {"semaforo.hsv_verde_v_min": 150})) != base
    assert stage1_fingerprint(apply_overrides(cfg, {"tracking.imgsz": 960})) != base


def test_conteo_escenario_sintetico(tmp_path: Path) -> None:
    tracks_path = tmp_path / "tracks.jsonl"
    _escribir_tracks_sinteticos(tracks_path)
    cfg = load_config(CONFIG)
    geom = build_scene_geometry(cfg, W, H)
    data = load_tracks(tracks_path)
    res = count_from_tracks(data, cfg, geom, class_resolver=None)
    assert res.counts == ESPERADO, (res.counts, res.events)

    por_id = {e["id_seguimiento"]: e for e in res.events}
    assert por_id[1]["evento"] == "transito_legal"
    assert por_id[2]["evento"] == "cruce_en_rojo" and por_id[2]["infraccion"] == "si"
    assert por_id[5]["evento"] == "cruce_rayado" and por_id[5]["infraccion"] == "no"
    assert por_id[6]["evento"] == "cruce_indebido" and por_id[6]["infraccion"] == "si"
    assert por_id[7]["evento"] == "cruce_rayado" and por_id[7]["estado_semaforo_peatonal"] == "rojo"
    assert por_id[9]["miembros"] == [9, 10]  # fragmentos unidos en una sola cadena
    assert 3 not in por_id and 8 not in por_id

    # Coherencia de entregables
    csv_path = write_reporte_csv(res.events, tmp_path / "reporte_vial.csv")
    salida = build_salida("grupo/proyecto", "a" * 40, "2026-11-27T16:00:00-04:00", "2026-11-27T16:30:00-04:00",
                          "video.mp4", counts_from_events(res.events))
    salida_path = write_json(salida, tmp_path / "salida.json")
    ok, errs = validate_outputs(salida_path, csv_path)
    assert ok, errs


def test_variante_sin_stitching(tmp_path: Path) -> None:
    tracks_path = tmp_path / "tracks.jsonl"
    _escribir_tracks_sinteticos(tracks_path)
    cfg = apply_overrides(load_config(CONFIG), {"conteo.stitching.habilitado": False})
    geom = build_scene_geometry(cfg, W, H)
    res = count_from_tracks(load_tracks(tracks_path), cfg, geom)
    # Sin stitching el carro fragmentado (9+10) se pierde
    assert res.counts["carros"] == 1
    assert res.counts["infracciones"] == 3


def test_rescate_moto_oculta_en_cola(tmp_path: Path) -> None:
    """Una moto que aparece justo en la linea (oculta tras la cola) y baja hasta el primer plano SI cuenta."""
    tracks_path = tmp_path / "tracks.jsonl"
    _escribir_tracks_sinteticos(tracks_path)
    cfg = load_config(CONFIG)
    geom = build_scene_geometry(cfg, W, H)
    from src.geometry import polyline_y_at

    y0 = polyline_y_at(geom.linea_detencion, 0.45 * W) / H + 0.01  # nace 1 % de H pasada la linea
    extra = []
    for i in range(int(56 * FPS_EFECTIVO), int(59 * FPS_EFECTIVO)):
        t = i / FPS_EFECTIVO
        fy = _lin(t, 56, 59, y0, 0.97)
        extra.append((2 * i, t, [99, "moto", 0.8, (0.45 - 0.015) * W, (fy - 0.08) * H, (0.45 + 0.015) * W, fy * H]))
    recs = [json.loads(l) for l in tracks_path.read_text(encoding="utf-8").splitlines() if l.strip()]
    by_f = {r["f"]: r for r in recs}
    for f, t, det in extra:
        by_f[f]["d"].append(det)
    tracks_path.write_text("\n".join(json.dumps(r) for r in recs) + "\n", encoding="utf-8")

    con = count_from_tracks(load_tracks(tracks_path), cfg, geom)
    assert con.counts["motos"] == ESPERADO["motos"] + 1, con.counts
    sin = count_from_tracks(load_tracks(tracks_path),
                            apply_overrides(cfg, {"conteo.vehiculos.rescate_moto_inicio_en_linea": False}), geom)
    assert sin.counts["motos"] == ESPERADO["motos"], sin.counts


def test_respaldo_vlm_clase() -> None:
    """El VLM de respaldo nunca tumba el conteo: contenido vacio -> None; respuesta segura -> su clase."""
    from src.counting import _clase_por_vlm

    class _Cliente:
        def __init__(self, resp):
            self.resp = resp

        def vlm_verify_json(self, prompt, image_bgr, max_tokens=120):
            if isinstance(self.resp, Exception):
                raise self.resp
            return self.resp

    crop = np.zeros((384, 384, 3), dtype=np.uint8)
    assert _clase_por_vlm(_Cliente(TypeError("content None")), crop, "camion") is None
    assert _clase_por_vlm(_Cliente(None), crop, "camion") is None
    assert _clase_por_vlm(_Cliente({"categoria": "autobus", "confianza": 0.4}), crop, "camion") is None
    assert _clase_por_vlm(_Cliente({"categoria": "Autobus", "confianza": 0.9}), crop, "camion") == "autobus"


class _TrackerFalso:
    """Un carro que baja por x=0.6 y cruza la linea de detencion."""

    def __init__(self, w: int, h: int, n_frames: int) -> None:
        self.w, self.h, self.n = w, h, n_frames

    def track_frame(self, frame_bgr: np.ndarray, frame_idx: int) -> List[Detection]:
        y = (0.60 + 0.35 * frame_idx / max(1, self.n - 2)) * self.h
        x = 0.60 * self.w
        box = (x - 0.05 * self.w, y - 0.12 * self.h, x + 0.05 * self.w, y)
        return [Detection(track_id=1, categoria="carro", conf=0.9, bbox=box)]


def _crear_video(path: Path, n: int, w: int, h: int, fps: float) -> None:
    writer = cv2.VideoWriter(str(path), cv2.VideoWriter_fourcc(*"mp4v"), fps, (w, h))
    for i in range(n):
        frame = np.full((h, w, 3), 60, dtype=np.uint8)
        cv2.putText(frame, str(i), (20, h - 20), cv2.FONT_HERSHEY_SIMPLEX, 1.0, (255, 255, 255), 2)
        writer.write(frame)
    writer.release()


def test_pipeline_con_reanudacion(tmp_path: Path) -> None:
    w, h, n = 640, 368, 90
    video = tmp_path / "video.mp4"
    _crear_video(video, n, w, h, 30.0)
    cfg = apply_overrides(load_config(CONFIG), {"tracking.frame_stride": 2, "tracking.flush_cada_frames": 5})
    out = tmp_path / "out"
    ckpt = tmp_path / "ckpt"

    def factory():
        return _TrackerFalso(w, h, n)

    r1 = run_pipeline(video, cfg, out, ckpt, repo="grupo/proyecto", commit="b" * 40, max_frames=12,
                      tracker_factory=factory, use_openrouter=False)
    assert r1["status"] == "etapa1_incompleta"

    r2 = run_pipeline(video, cfg, out, ckpt, repo="grupo/proyecto", commit="b" * 40,
                      tracker_factory=factory, use_openrouter=False)
    assert r2["reto"] == "video"
    assert r2["cuentas"]["carros"] == 1
    ok, errs = validate_outputs(out / "salida.json", out / "reporte_vial.csv")
    assert ok, errs
    assert (out / "video_auditado.mp4").stat().st_size > 0

    recs = [json.loads(l) for l in (ckpt / "tracks.jsonl").read_text(encoding="utf-8").splitlines() if l.strip()]
    frames = [r["f"] for r in recs]
    assert frames == list(range(0, frames[-1] + 1, 2))  # sin huecos ni duplicados tras reanudar
    ids = {d[0] for r in recs for d in r["d"]}
    assert 1 in ids and 1_000_001 in ids  # IDs desplazados en la sesion 2

    # Recontar sin YOLO
    r3 = run_pipeline(video, cfg, out, ckpt, repo="grupo/proyecto", commit="b" * 40, solo_conteo=True,
                      skip_render=True, use_openrouter=False)
    assert r3["cuentas"] == r2["cuentas"]


if __name__ == "__main__":
    test_suavizado_semaforo()
    test_lienzo_api_minimo_280()
    test_huella_etapa1()
    test_respaldo_vlm_clase()
    for fn in (test_conteo_escenario_sintetico, test_variante_sin_stitching, test_rescate_moto_oculta_en_cola,
               test_pipeline_con_reanudacion):
        with tempfile.TemporaryDirectory() as d:
            fn(Path(d))
    print("TODAS LAS PRUEBAS PASARON")
````

## Prompt 8: Notebook de Colab y README

Copia desde aqui hasta el final de esta seccion:

````text
PROMPT 8 de 9. Crea o reemplaza estos archivos con el contenido EXACTO de cada bloque (sin cambiar ni un caracter). Cuando termines, responde solo con la lista de rutas creadas y espera el siguiente prompt.
````

### Archivo: `notebooks/auditoria_vial_colab.ipynb`

````json
{
 "cells": [
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# Auditoría Vial v6 — Hackatón Venezuela INNOVA 2026\n",
    "\n",
    "Pipeline en 3 etapas:\n",
    "1. **YOLO11m + ByteTrack** → `tracks.jsonl` en Google Drive (reanudable si Colab se corta).\n",
    "2. **Conteo offline** con las reglas de la sección 3 (línea de detención, compuerta peatonal, semáforo de dos cabezales).\n",
    "3. **Render** de `video_auditado.mp4` (960x544) con cajas, IDs, semáforo y contadores.\n",
    "\n",
    "Si Colab se desconecta: ejecuta otra vez las celdas 1, 2, 3 y 5. La etapa 1 continúa desde el último checkpoint."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# 1. GPU y Google Drive\n",
    "!nvidia-smi\n",
    "from google.colab import drive\n",
    "drive.mount('/content/drive')"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# 2. Parámetros y secretos (nunca escribas tokens en el código: usa Colab Secrets)\n",
    "import os\n",
    "\n",
    "try:\n",
    "    from google.colab import userdata\n",
    "    GITLAB_TOKEN = userdata.get(\"GITLAB_TOKEN\") or \"\"\n",
    "    os.environ[\"OPENROUTER_API_KEY\"] = userdata.get(\"OPENROUTER_API_KEY\") or \"\"\n",
    "except Exception:\n",
    "    GITLAB_TOKEN = \"\"\n",
    "\n",
    "GITLAB_USER = \"oliviergm8\"\n",
    "GITLAB_REPO_PATH = \"desafios-y-desarrollo-de-aplicaciones-en-inteligencia-artificial/guarico/31114123/reconocimiento_video\"\n",
    "GITLAB_BRANCH = \"desarrollo\"\n",
    "GITLAB_REPO_URL = (\n",
    "    f\"https://{GITLAB_USER}:{GITLAB_TOKEN}@gitlab.nube.gob.ve/{GITLAB_REPO_PATH}.git\"\n",
    "    if GITLAB_TOKEN\n",
    "    else f\"https://gitlab.nube.gob.ve/{GITLAB_REPO_PATH}.git\"\n",
    ")\n",
    "REPO_DIR = \"/content/auditoria-vial-innova2026\"\n",
    "REPO_ZIP_FALLBACKS = [\"/content/repo_colab.zip\", \"/content/drive/MyDrive/repo_colab.zip\"]\n",
    "VIDEO_PATH = \"/content/lote/video.mp4\"\n",
    "CONFIG_PATH = f\"{REPO_DIR}/config/interseccion_default.json\"\n",
    "CKPT_BASE = \"/content/drive/MyDrive/innova2026_ckpt_v6\"\n",
    "DRIVE_BACKUP_DIR = \"/content/drive/MyDrive/innova2026_salidas_v6\"\n",
    "COMMIT_OVERRIDE = \"\"  # Solo si usas el ZIP (sin .git): pega aqui el hash del commit congelado\n",
    "\n",
    "os.environ[\"GITLAB_REPO\"] = GITLAB_REPO_PATH\n",
    "os.environ[\"OPENROUTER_HTTP_REFERER\"] = f\"https://gitlab.nube.gob.ve/{GITLAB_REPO_PATH}\"\n",
    "print(\"OpenRouter con clave:\", bool(os.environ.get(\"OPENROUTER_API_KEY\")))\n",
    "print(\"Video:\", VIDEO_PATH, \"| existe:\", os.path.exists(VIDEO_PATH))"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# 3. Código (GitLab con respaldo ZIP), dependencias y pruebas rápidas\n",
    "import os\n",
    "import subprocess\n",
    "\n",
    "if not os.path.exists(REPO_DIR):\n",
    "    cloned = False\n",
    "    try:\n",
    "        res = subprocess.run([\"git\", \"clone\", \"-b\", GITLAB_BRANCH, GITLAB_REPO_URL, REPO_DIR],\n",
    "                             capture_output=True, text=True, timeout=60)\n",
    "        cloned = res.returncode == 0\n",
    "        if not cloned:\n",
    "            err = res.stderr.strip()\n",
    "            print(\"Clonado falló:\", err.replace(GITLAB_TOKEN, \"***\") if GITLAB_TOKEN else err)\n",
    "    except subprocess.TimeoutExpired:\n",
    "        print(\"Timeout con gitlab.nube.gob.ve; se usa el ZIP de respaldo\")\n",
    "    if not cloned:\n",
    "        zip_found = next((p for p in REPO_ZIP_FALLBACKS if os.path.exists(p)), None)\n",
    "        if not zip_found:\n",
    "            raise FileNotFoundError(f\"Sin GitLab ni ZIP en {REPO_ZIP_FALLBACKS}\")\n",
    "        subprocess.run([\"unzip\", \"-q\", \"-o\", zip_found, \"-d\", \"/content\"], check=True)\n",
    "\n",
    "%cd {REPO_DIR}\n",
    "!pip install -q -r requirements.txt\n",
    "!git log -1 --format=\"%H %s\" || echo \"Sin .git: pasa --commit manualmente al pipeline\"\n",
    "!python3 -m pytest -q tests"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# 4. Calibración: las líneas deben caer sobre la escena y el semáforo debe leerse bien\n",
    "from IPython.display import Image, display\n",
    "\n",
    "%cd {REPO_DIR}\n",
    "!python3 -m tools.calibrar_roi --video \"$VIDEO_PATH\" --config \"$CONFIG_PATH\" --out /content/calibracion_preview.jpg --muestras-semaforo 16 --paso-s 10\n",
    "display(Image(\"/content/calibracion_preview.jpg\", width=1200))\n",
    "display(Image(\"/content/calibracion_preview_semaforo.jpg\"))\n",
    "# Prueba de la API de OpenRouter (1 consulta, ~0.00002 USD). Si falla, revisa el Secret OPENROUTER_API_KEY\n",
    "!python3 -m tools.probar_openrouter --video \"$VIDEO_PATH\""
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# 5. Pipeline completo (reanudable). Si se corta, ejecuta otra vez las celdas 1, 2, 3 y esta.\n",
    "import os\n",
    "\n",
    "stem = os.path.splitext(os.path.basename(VIDEO_PATH))[0]\n",
    "CHECKPOINT_DIR = f\"{CKPT_BASE}/{stem}_{os.path.getsize(VIDEO_PATH)}\"\n",
    "EXTRA_ARGS = f\"--commit {COMMIT_OVERRIDE}\" if COMMIT_OVERRIDE else \"\"\n",
    "print(\"Checkpoints:\", CHECKPOINT_DIR)\n",
    "%cd {REPO_DIR}\n",
    "!python3 -m src.pipeline --video \"$VIDEO_PATH\" --config \"$CONFIG_PATH\" --output-dir \"$REPO_DIR\" --checkpoint-dir \"$CHECKPOINT_DIR\" $EXTRA_ARGS"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# 6. (Opcional) Comparar interpretaciones sobre las mismas pistas, sin volver a correr YOLO\n",
    "%cd {REPO_DIR}\n",
    "!python3 -m tools.variantes --config \"$CONFIG_PATH\" --checkpoint-dir \"$CHECKPOINT_DIR\"\n",
    "# Para aplicar una variante: edita config/interseccion_default.json y ejecuta:\n",
    "# !python3 -m src.pipeline --video \"$VIDEO_PATH\" --config \"$CONFIG_PATH\" --output-dir \"$REPO_DIR\" --checkpoint-dir \"$CHECKPOINT_DIR\" --solo-conteo"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": [
    "# 7. Validar, mostrar y respaldar en Drive\n",
    "import os\n",
    "import shutil\n",
    "\n",
    "%cd {REPO_DIR}\n",
    "!python3 -m src.validator --salida \"$REPO_DIR/salida.json\" --csv \"$REPO_DIR/reporte_vial.csv\"\n",
    "!ls -lh salida.json reporte_vial.csv video_auditado.mp4 resumen_ejecutivo.json\n",
    "!cat salida.json\n",
    "os.makedirs(DRIVE_BACKUP_DIR, exist_ok=True)\n",
    "for fname in (\"salida.json\", \"reporte_vial.csv\", \"video_auditado.mp4\", \"resumen_ejecutivo.json\"):\n",
    "    if os.path.exists(fname):\n",
    "        shutil.copy2(fname, os.path.join(DRIVE_BACKUP_DIR, fname))\n",
    "print(\"Respaldo en\", DRIVE_BACKUP_DIR)"
   ]
  }
 ],
 "metadata": {
  "accelerator": "GPU",
  "colab": {
   "gpuType": "T4",
   "provenance": []
  },
  "kernelspec": {
   "display_name": "Python 3",
   "name": "python3"
  },
  "language_info": {
   "name": "python"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 0
}
````

### Archivo: `README.md`

````markdown
# Sistema Autónomo de Auditoría Vial e Infracciones — Hackatón Venezuela INNOVA 2026 (v6)

Pipeline de visión por computadora para Google Colab con GPU. Cuenta carros, motos, autobuses y
personas que cruzan la vía principal, y detecta infracciones según la sección 3 del enunciado.
Genera `salida.json`, `reporte_vial.csv` y `video_auditado.mp4`, siempre coherentes entre sí.

## Arquitectura (3 etapas)

| Etapa | Módulo | Qué hace | Reanudable |
|---|---|---|---|
| 1 | `src/stage1_tracking.py` | YOLO11m + ByteTrack sobre el video. Vuelca cada frame procesado (cajas, IDs, clase y lectura cruda del semáforo) a `tracks.jsonl` en Drive. | Sí: checkpoint cada 300 frames procesados. |
| 2 | `src/counting.py` | Conteo offline con las reglas del reto: suavizado del semáforo, unión de IDs, cruce de línea, compuerta peatonal y deduplicación. | Se puede repetir en segundos (`--solo-conteo`). |
| 3 | `src/render.py` | `video_auditado.mp4` a 960x544 con cajas, IDs, semáforo, zonas y panel de contadores. | Se regenera completo (pocos minutos). |

`src/pipeline.py` orquesta las 3 etapas, escribe los entregables y los valida con `src/validator.py`.

## Reglas implementadas

- **Vehículos**: se cuentan cuando su punto de apoyo (centro inferior de la caja) pasa de *aguas arriba* de la
  línea de detención a *aguas abajo* (margen de 3,5 % de la altura) y no regresa. Sirve para recto, giro a la
  izquierda y giro a la derecha. Un carro detenido sobre la línea, con la caja tapada por peatones, no se cuenta.
- **Infracción vehicular**: cruzar la línea mientras el semáforo **peatonal** está en **verde**. Los camiones
  no tienen cuenta propia, pero sí suman a infracciones.
- **Clases**: `truck` de YOLO pasa a `carro` por defecto (las pickups y camionetas son carros según el enunciado).
  Si hay clave de OpenRouter, los casos dudosos entre carro, autobús y camión los decide `microsoft/microsoft-decision-1.1`
  (unos 1 s y 0,00002 USD por consulta). La API rechaza imágenes con algún lado menor de 280 px, por eso cada
  recorte se centra en un lienzo de 384x384 (`letterbox_square`). En v5 esas consultas fallaban en silencio.
- **Peatones**: se cuentan al cruzar la compuerta central (x = 0,50) dentro de la zona peatonal (rayado + franja
  de unos 12 m). Dentro del rayado (con tolerancia de 3 % de la altura) se clasifica como `cruce_rayado`; fuera,
  como `cruce_indebido`. Los motorizados y ciclistas se descartan por solape con la moto o bicicleta y por velocidad.
- **Infracción peatonal**: `cruce_indebido` con cualquier luz, o `cruce_rayado` con el semáforo peatonal en **rojo**.
  La luz se evalúa 3 s antes de pasar por la compuerta (aproximadamente cuando el peatón empezó a cruzar).
- **Semáforo**: hay dos cabezales y manda el **derecho**. Si se ven ambos colores, el verde a la derecha del rojo
  significa «verde». Las lecturas dudosas mantienen el estado anterior y se eliminan los parpadeos menores de 2,5 s.

## Estructura

```
config/interseccion_default.json   Geometría medida (normalizada 0-1) y todos los parámetros
config/bytetrack_v6.yaml           Tracker afinado (buffer de 60 frames)
src/pipeline.py                    Orquestador y CLI
src/stage1_tracking.py             Etapa 1 (reanudable)
src/counting.py                    Etapa 2 (reglas del reto)
src/render.py                      Etapa 3 (video auditado)
src/traffic_light.py               Lectura y suavizado del semáforo peatonal
src/geometry.py                    Polilínea de detención, polígonos e IoU
src/config_loader.py               Carga de config/.env y geometría en píxeles
src/outputs.py                     CSV, salida.json y resumen_ejecutivo.json
src/tracker.py                     Wrapper de Ultralytics
src/openrouter_client.py           Cliente OpenRouter (sin cambios desde v5)
src/decision_optimizer.py          Desambiguación de clase (sin cambios desde v5)
src/validator.py                   Validador estricto (sin cambios desde v5)
tools/calibrar_roi.py              Imagen de calibración y lectura del semáforo
tools/variantes.py                 Tabla de cuentas con distintas interpretaciones
tools/probar_openrouter.py         1 consulta real al modelo de decision (verifica la clave)
tests/test_end_to_end.py           Escenario sintético y prueba de reanudación
notebooks/auditoria_vial_colab.ipynb
```

## Uso en Colab

Abre `notebooks/auditoria_vial_colab.ipynb` y ejecuta las celdas en orden. Por línea de comandos:

```bash
pip install -q -r requirements.txt
python3 -m pytest -q tests
python3 -m tools.calibrar_roi --video /content/lote/video.mp4 --out /content/calibracion_preview.jpg
python3 -m src.pipeline --video /content/lote/video.mp4 --config config/interseccion_default.json \
    --output-dir . --checkpoint-dir /content/drive/MyDrive/innova2026_ckpt_v6/video
python3 -m src.validator --salida salida.json --csv reporte_vial.csv
```

- **Si Colab se corta**: vuelve a lanzar el mismo comando. La etapa 1 continúa desde el último checkpoint en Drive.
- **Recontar sin YOLO** (después de cambiar parámetros de `conteo` en el JSON): añade `--solo-conteo`.
- **Si cambias `tracking`, el semáforo o su ROI** (`zonas.semaforo_*`), la etapa 1 se rehace sola desde el frame 0, porque `tracks.jsonl` guarda la lectura del semáforo. `--solo-conteo` lo rechaza con un error. Calibra el semáforo **antes** de la corrida completa.
- **Reanudación**: avanza el video en orden hasta el último frame guardado (no usa seek), para que los frames coincidan con el render. Si `tracks.jsonl` quedó más corto que el estado, reanuda desde lo que realmente hay.
- **Render**: si ffmpeg falla a mitad de camino, se repite con OpenCV mp4v para no perder el video.
- **Comparar interpretaciones**: `python3 -m tools.variantes --checkpoint-dir <carpeta>` imprime una tabla de cuentas.
- `inicio` en `salida.json` es el arranque de la etapa 1 y `fin` es el final de la ejecución que escribe los entregables.

## Parámetros que más mueven el puntaje (`config/interseccion_default.json`)

| Parámetro | Valor | Efecto |
|---|---|---|
| `conteo.vehiculos.margen_aguas_abajo` | 0.035 | Menor valor cuenta más vehículos, pero aumenta el riesgo de falsos cruces. |
| `conteo.vehiculos.camion_como` | `carro` | Con `camion`, los camiones no suman carros. |
| `conteo.vehiculos.peso_voto_moto` | 3.0 | Multiplica los votos de clase moto: YOLO confunde motos con carro/peaton en la cola. |
| `conteo.vehiculos.rescate_moto_inicio_en_linea` | true | Cuenta motos que aparecen ya sobre la linea (ocultas tras la cola) y bajan hasta el primer plano. |
| `conteo.vehiculos.rescate_max_d_inicio` / `rescate_min_d_max` | 0.06 / 0.15 | Limites del rescate (fraccion de la altura). |
| `conteo.vehiculos.umbral_bus` | 0.2 | Fraccion minima de votos autobus para llamar bus a una pista (YOLO etiqueta busetas como camion). |
| `openrouter.decision_model` / `fallback_vlm_model` | microsoft-decision-1.1 / gpt-6-luna | Verifican con una foto los vehiculos dudosos (unas 14 consultas, menos de 1 centavo de dolar). Si el endpoint de decisiones falla, responde automaticamente el VLM de respaldo. |
| `conteo.peatones.margen_rayado_rel` | 0.03 | Tolerancia del rayado. Más alto da más `cruce_rayado` y menos infracciones. |
| `conteo.peatones.lookback_semaforo_s` | 3.0 | Con 0, la luz se evalúa justo en la compuerta. |
| `tracking.frame_stride` | 2 | Con 1 se procesan todos los frames: más precisión y el doble de tiempo. |
| `tracking.imgsz` | 1280 | Resolución de inferencia. 960 es más rápido. |

## Tiempos esperados (T4, video de 15 min a 30 fps)

La etapa 1 tarda unos 12–20 min (imgsz 1280, stride 2). La etapa 2 tarda menos de 1 min, más las
consultas a OpenRouter si hay clave. La etapa 3 tarda unos 4–6 min.

## Si la cámara del video de evaluación está encuadrada distinto

1. Ejecuta `tools/calibrar_roi.py` y revisa la imagen: la línea roja debe quedar sobre la línea blanca de detención,
   el polígono blanco sobre el rayado y el rectángulo magenta debe contener **ambos** cabezales del semáforo.
2. Ajusta las coordenadas normalizadas en `config/interseccion_default.json`, usando la rejilla de 0,05 como guía.
3. Revisa la lectura impresa del semáforo: debe alternar verde y rojo en fases de unos 40 s.
````

## Prompt 9: Verificación exacta, pruebas y commit

````text
PROMPT 9 de 9. Ya tienes todos los archivos de v6. Ahora:

1) Confirma que borraste src/checkpoint.py, src/renderer.py y PLAN_DE_DESARROLLO.md, y que NO
   modificaste src/validator.py, src/openrouter_client.py, src/decision_optimizer.py, .gitignore
   ni .gitlab-ci.yml.

2) Ejecuta (o dame para ejecutar en Colab, desde la raíz del repo) este script de verificación.
   Si algún archivo sale DIFERENTE o NO EXISTE, vuelve a escribir ESE archivo copiando exactamente
   el bloque que te pasé y repite la verificación hasta que imprima TODO EXACTO.

import hashlib, pathlib
ESPERADO = {
    "config/interseccion_default.json": "d37291e1af9dbbfcb8d5b120cc20d97a11625bb0f9d88858ef645718d82ce56b",
    "config/bytetrack_v6.yaml": "7fbac8b5f94858046de2af56498b91f9076e9ab0affb81c6261a04aad8fa55ab",
    "requirements.txt": "77563e86c1759d137cf490176397da347d34602b825fdab2737889566ef6bc41",
    ".env.example": "6db6c692e18d9b4a856dfa803e669cea82a3a93e47c6735f5d76fe9f126f9d9e",
    "src/__init__.py": "564701ff73dd82edb221f6c6f083963e2354e84042b513df637356512be8cf0d",
    "tools/__init__.py": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "tests/__init__.py": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "src/config_loader.py": "a53b2e28df675e78b892ab68c6d197dfea5cd2d27c8a0079806cd333d6cd94c9",
    "src/geometry.py": "3de8681669cc20ae97174a285332de1585249bd183d524d41017bc8e9ca80255",
    "src/traffic_light.py": "2959769033684a0cbbdb7e0740c01acd5907c5e917dbfc3099ab23ab004340c3",
    "src/tracker.py": "ef996825e593a8d2b0c47febce2791c60d9ef76104697810456128727ddac70d",
    "src/outputs.py": "619f8432b645bfee3d64f29cdee4c8ab2c8ef677b918b006f6ee0084fcf0f619",
    "src/stage1_tracking.py": "6662355f3f7164e099c503726427eaaad979e6f7e2905a7c1ade3dc594793128",
    "src/counting.py": "8ac24a72fb81356ca424d5440751d0aa28d0888ba054868a5ae39985e83e75f8",
    "src/render.py": "79916fa67f9869786db0aaf92af83fca97069cdbbc76635d221dfb2b1652d1bd",
    "src/pipeline.py": "ad665993c81d9240e20a34850d766c18262947afa6a73f74662bb2877416cd7d",
    "tools/calibrar_roi.py": "c0d2c14773221ce932daec537d5360050104180706d677dc60126c076daa8dc1",
    "tools/variantes.py": "ebdc49b46e2d8ebd88a24aa8858639c36cd001cc6fdd22983cd81a24b5d1e63e",
    "tools/probar_openrouter.py": "5e12aafab345b08f53cd8d5d12d1712272b7372bb4e816c81746ef0c73220d3d",
    "tests/test_end_to_end.py": "05299c326df02e5df9c71a8b43a52512b3e963a138b4594996bbb2e232ada6f2",
    "notebooks/auditoria_vial_colab.ipynb": "4d29db2e02f09b959ce5385153bfb48c55ec43590de6e9043e82a45c637ef252",
    "README.md": "46f4e42fac2a3af5a11ce06f67a6dfcb77c19ecce503fdff39377d3a54aacddb",
}
mal = []
for ruta, sha in ESPERADO.items():
    p = pathlib.Path(ruta)
    if not p.exists():
        mal.append((ruta, "NO EXISTE"))
        continue
    h = hashlib.sha256(p.read_bytes().replace(b"\r\n", b"\n").rstrip()).hexdigest()
    if h != sha:
        mal.append((ruta, "DIFERENTE"))
for viejo in ("src/checkpoint.py", "src/renderer.py", "PLAN_DE_DESARROLLO.md"):
    if pathlib.Path(viejo).exists():
        mal.append((viejo, "DEBE BORRARSE"))
print("TODO EXACTO" if not mal else mal)

3) En Colab con GPU: pip install -q -r requirements.txt && python3 -m pytest -q tests
   Deben pasar 8 pruebas. Si alguna falla, muéstrame el error completo. No cambies el código para
   "arreglarlo" sin que yo lo apruebe.
   Luego, con el Secret OPENROUTER_API_KEY cargado: python3 -m tools.probar_openrouter --video /content/lote/video.mp4
   Debe imprimir fuente=decision_1_1 (en el video de práctica, a los 70 s, categoria=autobus).

4) Haz commit en la rama "desarrollo" con el mensaje:
   "v6: geometria corregida, pipeline en 3 etapas reanudable"
   y haz push. Dime el hash del commit.
````

---

## Para ti (no se pega a Gemini): checklist del día de la prueba

1. **Antes de las 16:00**: ten el commit v6 en `desarrollo`, y `repo_colab.zip` en Drive como respaldo
   (carpeta raíz `auditoria-vial-innova2026/`). Los Secrets de Colab deben tener `OPENROUTER_API_KEY`
   y, si clonas, `GITLAB_TOKEN`. Revoca el token que quedó expuesto en el chat compartido y crea uno nuevo.
2. **Celdas 1–3**: GPU, parámetros y código. Las pruebas deben pasar.
3. **Celda 4 (calibración)**: abre la imagen y verifica tres cosas:
   - La línea roja está sobre la línea blanca de detención (detrás del rayado).
   - El polígono blanco cubre el rayado.
   - El rectángulo magenta contiene los dos cabezales del semáforo.

   En la tabla impresa, el semáforo debe alternar verde y rojo en fases de unos 40 s. Si el encuadre
   cambió, ajusta las coordenadas en `config/interseccion_default.json` con la rejilla de la imagen.
   Hazlo **antes** de la celda 5: si cambias el semáforo o su ROI después, la etapa 1 (YOLO, unos 25 min)
   se rehace desde cero, porque `tracks.jsonl` guarda la lectura del semáforo. Los parámetros de `conteo`
   sí se pueden cambiar después con `--solo-conteo`.
4. **Celda 5**: el pipeline completo tarda unos 25 min en una T4 para 15 min de video. Si Colab se corta,
   vuelve a correr las celdas 1, 2, 3 y 5: continúa solo. Si usaste el ZIP sin `.git`, pon
   `COMMIT_OVERRIDE` en la celda 2 antes de la 5.
5. **Celda 7**: valida, revisa `salida.json` y respalda en Drive. Después sube los entregables a `desarrollo`.

## Para ti: cómo usar el evaluador de práctica (solo da el total)

1. Corre v6 completo sobre el video de práctica y envía el resultado. Ese es tu **punto base**.
2. Corre la celda 6 (`tools/variantes.py`). Imprime las cuentas de cada interpretación sin volver a correr YOLO.
3. Prueba **una** variante a la vez:
   - Cambia el parámetro en el JSON.
   - Corre `--solo-conteo`, que tarda segundos más el render.
   - Envía el resultado.

   Quédate con lo que suba el total. Orden sugerido, por peso en la nota:
   - Infracciones (peso 7): `lookback_semaforo_s`, `margen_rayado_rel`.
   - Motos (peso 5): `margen_aguas_abajo`.
   - Personas (peso 4): `margen_rayado_rel`, `min_span_x`.
4. Nunca envíes cuentas escritas a mano. Todo debe salir del pipeline para que CSV, JSON y video sean coherentes.

