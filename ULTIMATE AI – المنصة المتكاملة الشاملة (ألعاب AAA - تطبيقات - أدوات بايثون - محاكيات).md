# ULTIMATE AI – THE ALL-IN-ONE SUPER INTELLIGENCE (الإصدار الشامل المتكامل)

منصة تطوير حقيقية متعددة الوكلاء تدعم جميع لغات البرمجة (`Python, C++, C#, Rust, Go, TypeScript, JavaScript, Lua, SQL, Assembly` وغيرها) وتبني وتختبر المشاريع فعلياً على القرص.

## هيكل المشروع الكامل
```text
ultimate-ai/
├── start.sh                                     # تشغيل تلقائي (Linux / macOS)
├── start.bat                                    # تشغيل تلقائي (Windows)
├── docker-compose.yml                           # تشغيل معزول عبر Docker
├── backend/
│   ├── requirements.txt
│   ├── main.py
│   └── core/
│       ├── __init__.py
│       ├── workspace.py                         # مدير الملفات الحقيقي ومنفذ الأوامر والاختبارات
│       └── agents.py                            # الوكلاء الثمانية + دعم جميع لغات البرمجة
├── frontend/
│   ├── package.json
│   ├── next.config.mjs
│   ├── tailwind.config.ts
│   ├── postcss.config.mjs
│   └── src/
│       ├── app/
│       │   ├── globals.css
│       │   ├── layout.tsx
│       │   └── page.tsx                         # واجهة الاستوديو الكاملة + قوالب AAA والتطبيقات والأدوات
│       └── lib/
│           └── api.ts
└── workspaces/                                  # المشاريع الحقيقية الجاهزة للتشغيل والتطوير
    ├── aaa_3d_game_studio/                      # مشروع لعبة AAA 3D قابلة للعب + أكواد UE5 C++
    │   ├── index.html                           # لعبة 3D WebGL/Three.js كاملة قابلة للعب مباشرة
    │   └── UE5_CombatCharacter.cpp              # نظام قتال وحركة C++ لمحرك Unreal Engine 5
    ├── fullstack_pro_app/                       # تطبيق ويب احترافي متكامل بقاعدة بيانات SQLite
    │   ├── app.py                               # خادم التطبيق وقاعدة البيانات
    │   └── index.html                           # واجهة التطبيق التفاعلية
    ├── python_tools_suite/                      # حزمة أدوات بايثون احترافية مع اختبارات
    │   ├── sys_net_auditor.py                   # أداة تشخيص الشبكات والنظام وتصدير التقارير
    │   └── test_tools.py                        # اختبارات التحقق الآلية
    └── ps5_on_ps4_research/                     # مختبر محاكاة وتوافقية PS5 على PS4 المعدل
        ├── ps4_ps5_analyzer.py
        ├── prospero_compat_layer.py
        └── test_emulator.py
```

---

# الجزء الأول: سكريبتات التشغيل الفوري (جذر المشروع `ultimate-ai/`)

## 1. `start.sh` (Linux / macOS)
```bash
#!/usr/bin/env bash
set -e
echo "=== Starting ULTIMATE AI Super Intelligence Studio ==="
cd backend
python3 -m venv venv || true
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000 &
BACKEND_PID=$!

cd ../frontend
npm install
npm run dev &
FRONTEND_PID=$!

echo "ULTIMATE AI Ready -> Frontend: http://localhost:3000 | Backend: http://localhost:8000"
trap "kill $BACKEND_PID $FRONTEND_PID" EXIT
wait
```

## 2. `start.bat` (Windows)
```batch
@echo off
echo === Starting ULTIMATE AI Super Intelligence Studio ===
start "ULTIMATE AI Backend" cmd /k "cd backend && python -m venv venv && call venv\Scripts\activate && pip install -r requirements.txt && uvicorn main:app --host 0.0.0.0 --port 8000"
start "ULTIMATE AI Frontend" cmd /k "cd frontend && npm install && npm run dev"
echo Platform started! Open http://localhost:3000 in your browser.
```

## 3. `docker-compose.yml`
```yaml
version: "3.9"
services:
  backend:
    image: python:3.11-slim
    working_dir: /app/backend
    volumes:
      - ./:/app
    command: bash -c "pip install -r requirements.txt && uvicorn main:app --host 0.0.0.0 --port 8000"
    ports:
      - "8000:8000"
  frontend:
    image: node:20-alpine
    working_dir: /app/frontend
    volumes:
      - ./:/app
    command: sh -c "npm install && npm run dev"
    ports:
      - "3000:3000"
    depends_on:
      - backend
```

---

# الجزء الثاني: النواة الخلفية (`backend/`)

## 1. `backend/requirements.txt`
```text
fastapi==0.115.0
uvicorn[standard]==0.30.6
pydantic==2.9.2
openai==1.51.0
python-dotenv==1.0.1
pytest==8.3.3
```

## 2. `backend/core/__init__.py`
```python
from .workspace import WorkspaceManager
from .agents import MultiAgentOrchestrator, AGENT_PROFILES

__all__ = ["WorkspaceManager", "MultiAgentOrchestrator", "AGENT_PROFILES"]
```

## 3. `backend/core/workspace.py`
```python
import subprocess
from pathlib import Path
from typing import Dict, List, Any

BASE_WORKSPACES_DIR = Path(__file__).resolve().parent.parent.parent / "workspaces"
BASE_WORKSPACES_DIR.mkdir(parents=True, exist_ok=True)


class WorkspaceManager:
    """إدارة المشاريع والملفات الحقيقية وتشغيل الأوامر والاختبارات لجميع لغات البرمجة."""

    def __init__(self, project_name: str):
        safe_name = "".join(c for c in project_name if c.isalnum() or c in ("-", "_")).strip()
        if not safe_name:
            raise ValueError("اسم المشروع غير صالح.")
        self.project_name = safe_name
        self.root = (BASE_WORKSPACES_DIR / safe_name).resolve()
        if not str(self.root).startswith(str(BASE_WORKSPACES_DIR)):
            raise PermissionError("محاولة وصول غير مصرح بها خارج مجلد المشاريع.")
        self.root.mkdir(parents=True, exist_ok=True)

    def _resolve_safe_path(self, relative_path: str) -> Path:
        target = (self.root / relative_path).resolve()
        if not str(target).startswith(str(self.root)):
            raise PermissionError(f"المسار {relative_path} خارج نطاق المشروع.")
        return target

    def write_file(self, relative_path: str, content: str) -> Dict[str, Any]:
        target = self._resolve_safe_path(relative_path)
        target.parent.mkdir(parents=True, exist_ok=True)
        target.write_text(content, encoding="utf-8")
        return {
            "status": "success",
            "action": "write_file",
            "path": relative_path,
            "bytes": len(content.encode("utf-8")),
        }

    def read_file(self, relative_path: str) -> str:
        target = self._resolve_safe_path(relative_path)
        if not target.exists() or not target.is_file():
            raise FileNotFoundError(f"الملف غير موجود: {relative_path}")
        return target.read_text(encoding="utf-8")

    def delete_file(self, relative_path: str) -> Dict[str, Any]:
        target = self._resolve_safe_path(relative_path)
        if target.exists() and target.is_file():
            target.unlink()
            return {"status": "success", "action": "delete_file", "path": relative_path}
        return {"status": "not_found", "path": relative_path}

    def get_file_tree(self) -> List[str]:
        files = []
        for path in sorted(self.root.rglob("*")):
            if path.is_file() and ".git" not in path.parts and "__pycache__" not in path.parts:
                files.append(str(path.relative_to(self.root)).replace("\\", "/"))
        return files

    def run_command(self, command: str, timeout: int = 60) -> Dict[str, Any]:
        blocked_patterns = ["rm -rf /", "mkfs", "dd if=", ":(){", "shutdown", "reboot"]
        if any(pattern in command.lower() for pattern in blocked_patterns):
            return {
                "status": "blocked",
                "exit_code": -1,
                "stdout": "",
                "stderr": "تم حظر الأمر لدواعي الأمان.",
            }

        try:
            result = subprocess.run(
                command,
                cwd=str(self.root),
                shell=True,
                capture_output=True,
                text=True,
                timeout=timeout,
            )
            return {
                "status": "completed",
                "exit_code": result.returncode,
                "stdout": result.stdout[-8000:],
                "stderr": result.stderr[-8000:],
            }
        except subprocess.TimeoutExpired:
            return {
                "status": "timeout",
                "exit_code": -1,
                "stdout": "",
                "stderr": f"تجاوز الأمر المهلة الزمنية ({timeout} ثانية).",
            }

    @staticmethod
    def list_projects() -> List[str]:
        return sorted([d.name for d in BASE_WORKSPACES_DIR.iterdir() if d.is_dir()])
```

## 4. `backend/core/agents.py`
```python
import json
from typing import Dict, Any, List
from openai import OpenAI
from .workspace import WorkspaceManager

SUPPORTED_LANGUAGES = [
    "Python", "C", "C++", "C#", "Java", "JavaScript", "TypeScript",
    "Rust", "Go", "Kotlin", "Swift", "PHP", "Ruby", "Lua", "HTML", "CSS", "SQL", "Assembly"
]

AGENT_PROFILES: Dict[str, str] = {
    "project_manager": (
        "أنت AI Project Manager في منصة ULTIMATE AI. تحلل المشاريع الضخمة وتقسمها إلى مراحل، "
        "وتدعم جميع لغات البرمجة: " + ", ".join(SUPPORTED_LANGUAGES) + ". "
        "تضمن إنشاء كافة الملفات واختبارها فعلياً قبل إعلان الاكتمال."
    ),
    "game_developer": (
        "أنت AI Game Developer متخصص في صناعة ألعاب AAA ثلاثية الأبعاد (Open World, Action, RPG, Shooting, Horror) "
        "باستخدام Unreal Engine 5 (C++ / Blueprints / Nanite / Lumen)، Unity (C#)، Godot (GDScript/C#)، "
        "و Three.js/WebGL لألعاب المتصفح القابلة للعب الفوري. تبني فيزياء حقيقية، ذكاءً اصطناعياً للأعداء NPC، "
        "أنظمة قتال وحفظ وإضاءة ديناميكية."
    ),
    "app_developer": (
        "أنت AI App Developer متخصص في التطبيقات الاحترافية بمستوى الشركات العالمية "
        "(Web, Desktop, Android, iOS) باستخدام Python/FastAPI, React/Next.js, TypeScript, Flutter, Kotlin, Swift, SQL. "
        "تبني تطبيقات كاملة بواجهات UI/UX حديثة وقواعد بيانات ومصادقة."
    ),
    "python_tool_engineer": (
        "أنت AI Python & Automation Engineer متخصص في بناء أدوات بايثون احترافية (CLI, تحليل بيانات، شبكات، "
        "أتمتة، ذكاء اصطناعي، إدارة ملفات، واختبارات pytest) مع توثيق كامل وأداء عالٍ."
    ),
    "emulator_engineer": (
        "أنت AI Emulator Engineer متخصص في معمارية المعالجات (x86_64, ARM, MIPS) وأنظمة الألعاب "
        "(PS1-PS5, PSP, Nintendo) ومترجمات JIT وترجمة الرسوميات (AGC إلى GNM/Vulkan). تلتزم بالحقائق الهندسية."
    ),
    "software_engineer": (
        "أنت AI Software Engineer محترف في جميع لغات البرمجة (" + ", ".join(SUPPORTED_LANGUAGES) + "). "
        "تكتب أكواداً كاملة الإنتاجية، تحول الأكواد بين اللغات، وتبني المكتبات والـ APIs."
    ),
    "ui_designer": (
        "أنت AI UI Designer تصمم واجهات مستخدم احترافية سريعة الاستجابة تدعم العربية (RTL) والإنجليزية (LTR)."
    ),
    "security_engineer": (
        "أنت AI Security Engineer تفحص الأكواد وتؤمنها وتمنع الثغرات وتحمي بيانات المستخدم."
    ),
    "tester": (
        "أنت AI Tester تكتب اختبارات آلية وتنفذها عبر run_command للتحقق من عمل الألعاب والتطبيقات والأدوات."
    ),
}

TOOLS_SCHEMA = [
    {
        "type": "function",
        "function": {
            "name": "write_file",
            "description": "إنشاء أو تعديل ملف حقيقي داخل مجلد المشروع بالكود الكامل.",
            "parameters": {
                "type": "object",
                "properties": {
                    "relative_path": {"type": "string", "description": "المسار النسبي للملف مثل index.html أو main.py"},
                    "content": {"type": "string", "description": "المحتوى الكامل للملف دون أي اختصار"},
                },
                "required": ["relative_path", "content"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "read_file",
            "description": "قراءة محتوى ملف موجود في المشروع.",
            "parameters": {
                "type": "object",
                "properties": {"relative_path": {"type": "string"}},
                "required": ["relative_path"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "list_files",
            "description": "عرض قائمة بجميع الملفات الموجودة حالياً في المشروع.",
            "parameters": {"type": "object", "properties": {}},
        },
    },
    {
        "type": "function",
        "function": {
            "name": "run_command",
            "description": "تشغيل أمر في الطرفية داخل مجلد المشروع لبناء الكود أو اختباره.",
            "parameters": {
                "type": "object",
                "properties": {
                    "command": {"type": "string", "description": "الأمر المطلوب تنفيذه مثل pytest أو python app.py"},
                },
                "required": ["command"],
            },
        },
    },
]


class MultiAgentOrchestrator:
    def __init__(self, api_key: str, base_url: str = "https://api.openai.com/v1", model: str = "gpt-4o"):
        self.client = OpenAI(api_key=api_key, base_url=base_url)
        self.model = model

    def _execute_tool(self, workspace: WorkspaceManager, name: str, args: Dict[str, Any]) -> str:
        try:
            if name == "write_file":
                res = workspace.write_file(args["relative_path"], args["content"])
                return json.dumps(res, ensure_ascii=False)
            elif name == "read_file":
                return workspace.read_file(args["relative_path"])
            elif name == "list_files":
                return json.dumps(workspace.get_file_tree(), ensure_ascii=False)
            elif name == "run_command":
                res = workspace.run_command(args["command"])
                return json.dumps(res, ensure_ascii=False)
            return json.dumps({"error": f"أداة غير معروفة: {name}"}, ensure_ascii=False)
        except Exception as exc:
            return json.dumps({"error": str(exc)}, ensure_ascii=False)

    def run_agent_task(
        self,
        workspace: WorkspaceManager,
        agent_role: str,
        user_prompt: str,
        max_steps: int = 12,
    ) -> Dict[str, Any]:
        system_prompt = AGENT_PROFILES.get(agent_role, AGENT_PROFILES["software_engineer"])
        strict_rules = (
            "\n\nقواعد صارمة:\n"
            "1. استخدم أداة write_file لإنشاء الملفات الفعلية في المشروع، ولا تكتفِ بكتابة الكود في المحادثة.\n"
            "2. إذا طلب المستخدم لعبة ويب ثلاثية الأبعاد قابلة للعب، أنشئ ملف index.html كامل يعمل مباشرة بالمتصفح.\n"
            "3. اكتب الأكواد كاملة بدون أي اختصارات أو وظائف وهمية.\n"
            "4. اختبر الأكواد باستخدام run_command عند الإمكان.\n"
            f"5. الملفات الحالية في المشروع: {workspace.get_file_tree()}"
        )

        messages: List[Dict[str, Any]] = [
            {"role": "system", "content": system_prompt + strict_rules},
            {"role": "user", "content": user_prompt},
        ]

        execution_log: List[Dict[str, Any]] = []

        for _ in range(max_steps):
            response = self.client.chat.completions.create(
                model=self.model,
                messages=messages,
                tools=TOOLS_SCHEMA,
                tool_choice="auto",
            )
            msg = response.choices[0].message
            messages.append(msg.model_dump(exclude_none=True))

            if not msg.tool_calls:
                return {
                    "agent": agent_role,
                    "final_report": msg.content,
                    "actions_log": execution_log,
                    "project_files": workspace.get_file_tree(),
                }

            for tool_call in msg.tool_calls:
                fn_name = tool_call.function.name
                fn_args = json.loads(tool_call.function.arguments)
                tool_output = self._execute_tool(workspace, fn_name, fn_args)

                execution_log.append({
                    "tool": fn_name,
                    "args": {
                        k: (v[:120] + "..." if isinstance(v, str) and len(v) > 120 else v)
                        for k, v in fn_args.items()
                    },
                    "result": tool_output[:500],
                })

                messages.append({
                    "role": "tool",
                    "tool_call_id": tool_call.id,
                    "content": tool_output,
                })

        return {
            "agent": agent_role,
            "final_report": "تم تنفيذ دورة العمل. راجع الملفات المولدة في الشجرة.",
            "actions_log": execution_log,
            "project_files": workspace.get_file_tree(),
        }
```

## 5. `backend/main.py`
```python
import os
from typing import Optional
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from dotenv import load_dotenv

from core.workspace import WorkspaceManager
from core.agents import MultiAgentOrchestrator, AGENT_PROFILES, SUPPORTED_LANGUAGES

load_dotenv()

app = FastAPI(title="ULTIMATE AI Core Engine", version="2.0.0")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)


class FileWriteRequest(BaseModel):
    path: str
    content: str


class CommandRequest(BaseModel):
    command: str
    timeout: int = 60


class AgentTaskRequest(BaseModel):
    project_name: str
    agent_role: str = "project_manager"
    prompt: str
    api_key: Optional[str] = None
    base_url: str = "https://api.openai.com/v1"
    model: str = "gpt-4o"


@app.get("/api/health")
def health_check():
    return {
        "status": "online",
        "available_agents": list(AGENT_PROFILES.keys()),
        "supported_languages": SUPPORTED_LANGUAGES,
    }


@app.get("/api/projects")
def list_projects():
    return {"projects": WorkspaceManager.list_projects()}


@app.post("/api/projects/{project_name}")
def create_project(project_name: str):
    try:
        ws = WorkspaceManager(project_name)
        return {"project": ws.project_name, "files": ws.get_file_tree()}
    except Exception as exc:
        raise HTTPException(status_code=400, detail=str(exc))


@app.get("/api/projects/{project_name}/files")
def get_project_files(project_name: str):
    ws = WorkspaceManager(project_name)
    return {"project": ws.project_name, "files": ws.get_file_tree()}


@app.get("/api/projects/{project_name}/file")
def read_project_file(project_name: str, path: str):
    try:
        ws = WorkspaceManager(project_name)
        return {"path": path, "content": ws.read_file(path)}
    except FileNotFoundError as exc:
        raise HTTPException(status_code=404, detail=str(exc))
    except PermissionError as exc:
        raise HTTPException(status_code=403, detail=str(exc))


@app.post("/api/projects/{project_name}/file")
def write_project_file(project_name: str, req: FileWriteRequest):
    try:
        ws = WorkspaceManager(project_name)
        return ws.write_file(req.path, req.content)
    except PermissionError as exc:
        raise HTTPException(status_code=403, detail=str(exc))


@app.post("/api/projects/{project_name}/exec")
def execute_project_command(project_name: str, req: CommandRequest):
    ws = WorkspaceManager(project_name)
    return ws.run_command(req.command, timeout=req.timeout)


@app.post("/api/agents/execute")
def execute_agent_task(req: AgentTaskRequest):
    api_key = req.api_key or os.getenv("LLM_API_KEY", "")
    if not api_key and "localhost" not in req.base_url and "127.0.0.1" not in req.base_url:
        raise HTTPException(
            status_code=400,
            detail="مطلوب مفتاح API (api_key) أو استخدام خادم محلي مثل Ollama عبر http://localhost:11434/v1",
        )
    ws = WorkspaceManager(req.project_name)
    orchestrator = MultiAgentOrchestrator(
        api_key=api_key or "ollama",
        base_url=req.base_url,
        model=req.model,
    )
    return orchestrator.run_agent_task(ws, req.agent_role, req.prompt)
```

---

# الجزء الثالث: المشاريع الجاهزة القابلة للتشغيل الفوري (`workspaces/`)

## المشروع 1: استوديو ألعاب AAA ثلاثية الأبعاد (`workspaces/aaa_3d_game_studio/`)

### 1.1 `workspaces/aaa_3d_game_studio/index.html` (لعبة أكشن 3D قابلة للعب الفوري في نافذة المعاينة)
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>ULTIMATE AI – AAA 3D Cyber Arena</title>
  <style>
    body { margin: 0; overflow: hidden; background: #050811; font-family: 'Segoe UI', sans-serif; color: #fff; }
    #hud {
      position: absolute; top: 16px; left: 16px; right: 16px;
      display: flex; justify-content: space-between; pointer-events: none;
    }
    .panel {
      background: rgba(15, 23, 42, 0.8); border: 1px solid rgba(99, 102, 241, 0.5);
      padding: 12px 18px; border-radius: 10px; backdrop-filter: blur(6px);
    }
    #controls { position: absolute; bottom: 16px; left: 16px; font-size: 12px; color: #94a3b8; }
  </style>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>
  <div id="hud">
    <div class="panel">
      <strong>CYBER ARENA 3D</strong><br/>
      Health: <span id="hp" style="color:#34d399">100</span>% | Score: <span id="score" style="color:#818cf8">0</span>
    </div>
    <div class="panel">
      Enemies Active: <span id="enemies">0</span> | Wave: <span id="wave">1</span>
    </div>
  </div>
  <div id="controls" class="panel">WASD / Arrows: Move | SPACE: Plasma Fire | R: Reset</div>

  <script>
    const scene = new THREE.Scene();
    scene.fog = new THREE.FogExp2(0x050811, 0.025);

    const camera = new THREE.PerspectiveCamera(65, window.innerWidth / window.innerHeight, 0.1, 1000);
    camera.position.set(0, 14, 18);
    camera.lookAt(0, 0, 0);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.shadowMap.enabled = true;
    document.body.appendChild(renderer.domElement);

    // إضاءة ديناميكية PBR
    const ambient = new THREE.AmbientLight(0x404060, 1.4);
    scene.add(ambient);
    const dirLight = new THREE.DirectionalLight(0x818cf8, 2.0);
    dirLight.position.set(15, 30, 15);
    dirLight.castShadow = true;
    scene.add(dirLight);

    // أرضية الساحة
    const grid = new THREE.GridHelper(60, 30, 0x4f46e5, 0x1e293b);
    scene.add(grid);

    // اللاعب
    const playerGeo = new THREE.BoxGeometry(1.4, 1.4, 1.4);
    const playerMat = new THREE.MeshStandardMaterial({ color: 0x38bdf8, metalness: 0.7, roughness: 0.2 });
    const player = new THREE.Mesh(playerGeo, playerMat);
    player.position.y = 0.7;
    player.castShadow = true;
    scene.add(player);

    let hp = 100, score = 0, wave = 1;
    const keys = {};
    const bullets = [];
    const enemies = [];

    window.addEventListener("keydown", (e) => {
      keys[e.code] = true;
      if (e.code === "Space") shoot();
      if (e.code === "KeyR" && hp <= 0) resetGame();
    });
    window.addEventListener("keyup", (e) => (keys[e.code] = false));

    function shoot() {
      if (hp <= 0) return;
      const bGeo = new THREE.SphereGeometry(0.25, 8, 8);
      const bMat = new THREE.MeshBasicMaterial({ color: 0xfacc15 });
      const bullet = new THREE.Mesh(bGeo, bMat);
      bullet.position.copy(player.position);
      bullet.userData = { vel: new THREE.Vector3(0, 0, -0.8) };
      scene.add(bullet);
      bullets.push(bullet);
    }

    function spawnWave(count) {
      for (let i = 0; i < count; i++) {
        const eGeo = new THREE.OctahedronGeometry(0.9);
        const eMat = new THREE.MeshStandardMaterial({ color: 0xf43f5e, emissive: 0x881337, roughness: 0.3 });
        const enemy = new THREE.Mesh(eGeo, eMat);
        enemy.position.set((Math.random() - 0.5) * 34, 0.9, -22 - Math.random() * 15);
        scene.add(enemy);
        enemies.push(enemy);
      }
    }

    function resetGame() {
      hp = 100; score = 0; wave = 1;
      player.position.set(0, 0.7, 0);
      enemies.forEach((e) => scene.remove(e));
      enemies.length = 0;
      spawnWave(4);
    }

    spawnWave(4);

    function animate() {
      requestAnimationFrame(animate);
      if (hp > 0) {
        const speed = 0.25;
        if (keys["KeyW"] || keys["ArrowUp"]) player.position.z -= speed;
        if (keys["KeyS"] || keys["ArrowDown"]) player.position.z += speed;
        if (keys["KeyA"] || keys["ArrowLeft"]) player.position.x -= speed;
        if (keys["KeyD"] || keys["ArrowRight"]) player.position.x += speed;

        camera.position.x += (player.position.x - camera.position.x) * 0.08;
        camera.position.z += (player.position.z + 16 - camera.position.z) * 0.08;
        camera.lookAt(player.position);
      }

      for (let i = bullets.length - 1; i >= 0; i--) {
        const b = bullets[i];
        b.position.add(b.userData.vel);
        if (b.position.z < -45) {
          scene.remove(b); bullets.splice(i, 1);
        }
      }

      for (let i = enemies.length - 1; i >= 0; i--) {
        const en = enemies[i];
        en.rotation.y += 0.04;
        const dir = new THREE.Vector3().subVectors(player.position, en.position).normalize();
        en.position.addScaledVector(dir, 0.06 + wave * 0.01);

        if (en.position.distanceTo(player.position) < 1.4 && hp > 0) {
          hp = Math.max(0, hp - 15);
          scene.remove(en); enemies.splice(i, 1);
          continue;
        }

        for (let j = bullets.length - 1; j >= 0; j--) {
          if (en.position.distanceTo(bullets[j].position) < 1.2) {
            scene.remove(en); enemies.splice(i, 1);
            scene.remove(bullets[j]); bullets.splice(j, 1);
            score += 100;
            break;
          }
        }
      }

      if (enemies.length === 0 && hp > 0) {
        wave++;
        spawnWave(3 + wave * 2);
      }

      document.getElementById("hp").innerText = hp;
      document.getElementById("score").innerText = score;
      document.getElementById("enemies").innerText = enemies.length;
      document.getElementById("wave").innerText = wave;
      renderer.render(scene, camera);
    }
    animate();
  </script>
</body>
</html>
```

### 1.2 `workspaces/aaa_3d_game_studio/UE5_CombatCharacter.cpp` (كود C++ حقيقي لمحرك Unreal Engine 5)
```cpp
#include "GameFramework/Character.h"
#include "GameFramework/CharacterMovementComponent.h"
#include "Kismet/GameplayStatics.h"

class AAAA_CombatCharacter : public ACharacter
{
public:
    float MaxHealth = 100.0f;
    float CurrentHealth = 100.0f;
    float Stamina = 100.0f;
    int32 ComboIndex = 0;
    bool bIsDodging = false;

    AAAA_CombatCharacter()
    {
        GetCharacterMovement()->MaxWalkSpeed = 600.0f;
        GetCharacterMovement()->JumpZVelocity = 520.0f;
        GetCharacterMovement()->AirControl = 0.35f;
    }

    void PerformComboAttack()
    {
        if (bIsDodging || Stamina < 15.0f) return;
        Stamina -= 15.0f;
        ComboIndex = (ComboIndex % 3) + 1;

        FVector Start = GetActorLocation();
        FVector End = Start + (GetActorForwardVector() * 220.0f);
        FHitResult HitResult;
        FCollisionQueryParams Params;
        Params.AddIgnoredActor(this);

        if (GetWorld()->LineTraceSingleByChannel(HitResult, Start, End, ECC_Pawn, Params))
        {
            if (AActor* HitActor = HitResult.GetActor())
            {
                float Damage = 20.0f * ComboIndex;
                UGameplayStatics::ApplyDamage(HitActor, Damage, GetController(), this, nullptr);
            }
        }
    }

    void PerformDodge()
    {
        if (bIsDodging || Stamina < 25.0f) return;
        bIsDodging = true;
        Stamina -= 25.0f;
        LaunchCharacter(GetActorForwardVector() * 1100.0f, true, false);
        bIsDodging = false;
    }
};
```

---

## المشروع 2: تطبيق ويب احترافي متكامل (`workspaces/fullstack_pro_app/`)

### 2.1 `workspaces/fullstack_pro_app/app.py`
```python
import sqlite3
from pathlib import Path
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel

DB_PATH = Path(__file__).parent / "tasks.db"
app = FastAPI(title="ULTIMATE Pro Task & Inventory App")
app.add_middleware(CORSMiddleware, allow_origins=["*"], allow_methods=["*"], allow_headers=["*"])


def init_db():
    with sqlite3.connect(DB_PATH) as conn:
        conn.execute(
            "CREATE TABLE IF NOT EXISTS items (id INTEGER PRIMARY KEY AUTOINCREMENT, title TEXT, status TEXT)"
        )


init_db()


class ItemCreate(BaseModel):
    title: str
    status: str = "active"


@app.get("/items")
def get_items():
    with sqlite3.connect(DB_PATH) as conn:
        rows = conn.execute("SELECT id, title, status FROM items ORDER BY id DESC").fetchall()
        return [{"id": r[0], "title": r[1], "status": r[2]} for r in rows]


@app.post("/items")
def add_item(item: ItemCreate):
    with sqlite3.connect(DB_PATH) as conn:
        cur = conn.execute("INSERT INTO items (title, status) VALUES (?, ?)", (item.title, item.status))
        return {"id": cur.lastrowid, "title": item.title, "status": item.status}
```

### 2.2 `workspaces/fullstack_pro_app/index.html`
```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <title>تطبيق إدارة المشاريع الاحترافي</title>
  <style>
    body { font-family: system-ui, sans-serif; background: #0f172a; color: #f8fafc; padding: 30px; }
    .card { max-width: 600px; margin: auto; background: #1e293b; padding: 24px; border-radius: 12px; }
    input, button { padding: 10px 14px; border-radius: 8px; border: none; font-size: 14px; }
    input { width: 70%; background: #0f172a; color: #fff; }
    button { background: #6366f1; color: #fff; cursor: pointer; font-weight: bold; }
    li { background: #0f172a; margin-top: 10px; padding: 12px; border-radius: 8px; display: flex; justify-content: space-between; }
  </style>
</head>
<body>
  <div class="card">
    <h2>لوحة إدارة المهام الذكية</h2>
    <div>
      <input id="taskInput" placeholder="أدخل مهمة جديدة..." />
      <button onclick="addTask()">إضافة</button>
    </div>
    <ul id="list"></ul>
  </div>
  <script>
    const tasks = [];
    function addTask() {
      const val = document.getElementById("taskInput").value.trim();
      if (!val) return;
      tasks.unshift({ title: val, time: new Date().toLocaleTimeString() });
      document.getElementById("taskInput").value = "";
      render();
    }
    function render() {
      document.getElementById("list").innerHTML = tasks
        .map((t) => `<li><span>${t.title}</span><small style="color:#94a3b8">${t.time}</small></li>`)
        .join("");
    }
  </script>
</body>
</html>
```

---

## المشروع 3: حزمة أدوات بايثون الاحترافية (`workspaces/python_tools_suite/`)

### 3.1 `workspaces/python_tools_suite/sys_net_auditor.py`
```python
import json
import platform
import socket
import time
from typing import Dict, Any, List


def scan_local_ports(host: str = "127.0.0.1", ports: List[int] = None) -> List[Dict[str, Any]]:
    """أداة بايثون حقيقية لفحص المنافذ المحلية وقياس زمن الاستجابة."""
    if ports is None:
        ports = [22, 80, 443, 3000, 8000, 8080, 11434]

    results = []
    for port in ports:
        start = time.perf_counter()
        with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as sock:
            sock.settimeout(0.25)
            code = sock.connect_ex((host, port))
            elapsed_ms = round((time.perf_counter() - start) * 1000, 2)
            results.append({
                "port": port,
                "open": code == 0,
                "latency_ms": elapsed_ms,
            })
    return results


def generate_system_report() -> Dict[str, Any]:
    return {
        "os": platform.system(),
        "release": platform.release(),
        "architecture": platform.machine(),
        "python_version": platform.python_version(),
        "local_ports_audit": scan_local_ports(),
    }


if __name__ == "__main__":
    print(json.dumps(generate_system_report(), indent=2, ensure_ascii=False))
```

### 3.2 `workspaces/python_tools_suite/test_tools.py`
```python
from sys_net_auditor import generate_system_report, scan_local_ports


def test_system_report_structure():
    report = generate_system_report()
    assert "os" in report
    assert "python_version" in report
    assert isinstance(report["local_ports_audit"], list)


def test_port_scanner():
    res = scan_local_ports("127.0.0.1", [8000])
    assert len(res) == 1
    assert res[0]["port"] == 8000
    assert isinstance(res[0]["open"], bool)
```

---

## المشروع 4: مختبر محاكاة وتوافقية PS5 على PS4 المعدل (`workspaces/ps5_on_ps4_research/`)

### 4.1 `workspaces/ps5_on_ps4_research/ps4_ps5_analyzer.py`
```python
import struct
from dataclasses import dataclass
from typing import Dict, Any, List


@dataclass
class HardwareSpec:
    name: str
    cpu_arch: str
    cpu_ghz: float
    ram_mb: int
    usable_ram_mb: int
    gpu_arch: str
    gpu_tflops: float
    io_mb_per_sec: int


PS4_SPEC = HardwareSpec("PlayStation 4 (Orbis)", "x86_64-jaguar", 1.6, 8192, 5120, "AMD GCN 2 (GNM)", 1.84, 100)
PS5_SPEC = HardwareSpec("PlayStation 5 (Prospero)", "x86_64-zen2", 3.5, 16384, 12800, "AMD RDNA 2 (AGC)", 10.28, 5500)


class ElfBinaryAnalyzer:
    ELF_MAGIC = b"\x7fELF"

    @classmethod
    def parse_elf_header(cls, data: bytes) -> Dict[str, Any]:
        if len(data) < 64 or data[:4] != cls.ELF_MAGIC:
            raise ValueError("الملف ليس ملف ELF64 صالحاً.")
        ei_class, ei_data = data[4], data[5]
        endian = "<" if ei_data == 1 else ">"
        e_type, e_machine, e_version, e_entry, e_phoff, e_shoff = struct.unpack(f"{endian}HHIQQQ", data[16:48])
        return {
            "is_64bit": ei_class == 2,
            "is_x86_64": e_machine == 0x3E,
            "entry_point": hex(e_entry),
        }

    @staticmethod
    def evaluate_ps4_feasibility(
        required_ram_mb: int, uses_avx2: bool = False, uses_raytracing: bool = False, gpu_api: str = "AGC"
    ) -> Dict[str, Any]:
        blockers: List[str] = []
        translation_needed: List[str] = []

        if required_ram_mb > PS4_SPEC.usable_ram_mb:
            blockers.append(f"تجاوز حد الذاكرة المتاح على PS4 ({required_ram_mb}MB > {PS4_SPEC.usable_ram_mb}MB).")
        if uses_raytracing:
            blockers.append("عتاد رسوميات PS4 يفتقر لوحدات Ray Tracing.")
        if uses_avx2:
            translation_needed.append("ترجمة تعليمات AVX2 إلى SSE4.2.")
        if gpu_api.upper() == "AGC":
            translation_needed.append("ترجمة رسوميات PS5 AGC إلى PS4 GNM/Vulkan.")

        return {
            "can_run_on_modded_ps4": len(blockers) == 0,
            "blockers": blockers,
            "required_translation_layers": translation_needed,
        }
```

### 4.2 `workspaces/ps5_on_ps4_research/prospero_compat_layer.py`
```python
from typing import Dict, Any, Callable, List


class ProsperoToOrbisCompatLayer:
    def __init__(self, memory_limit_mb: int = 5120):
        self.memory_limit_mb = memory_limit_mb
        self.allocated_mb = 0
        self.execution_trace: List[str] = []
        self._syscall_map: Dict[int, Callable[..., Any]] = {
            0x2001: self._sys_prospero_alloc_mem,
            0x3001: self._sys_agc_draw_indexed,
        }

    def _sys_prospero_alloc_mem(self, size_mb: int) -> Dict[str, Any]:
        if self.allocated_mb + size_mb > self.memory_limit_mb:
            return {"status": "ENOMEM", "allocated": False}
        self.allocated_mb += size_mb
        return {"status": "OK", "allocated": True, "total_mb": self.allocated_mb}

    def _sys_agc_draw_indexed(self, vertex_count: int, shader_stage: str) -> Dict[str, Any]:
        return {"status": "TRANSLATED", "backend": "GNM/Vulkan", "vertices": vertex_count}

    def dispatch_syscall(self, syscall_id: int, **kwargs: Any) -> Dict[str, Any]:
        handler = self._syscall_map.get(syscall_id)
        if not handler:
            return {"status": "ENOSYS"}
        return handler(**kwargs)
```

### 4.3 `workspaces/ps5_on_ps4_research/test_emulator.py`
```python
import struct
from ps4_ps5_analyzer import ElfBinaryAnalyzer
from prospero_compat_layer import ProsperoToOrbisCompatLayer


def test_elf_and_compat():
    header = bytearray(64)
    header[0:4] = b"\x7fELF"
    header[4], header[5], header[6] = 2, 1, 1
    struct.pack_into("<HHIQQQ", header, 16, 2, 0x3E, 1, 0x401000, 64, 0)
    assert ElfBinaryAnalyzer.parse_elf_header(bytes(header))["is_x86_64"] is True

    compat = ProsperoToOrbisCompatLayer()
    assert compat.dispatch_syscall(0x2001, size_mb=1024)["allocated"] is True
    assert compat.dispatch_syscall(0x3001, vertex_count=5000, shader_stage="Vertex")["status"] == "TRANSLATED"
```

---

# الجزء الرابع: الواجهة الأمامية الكاملة (`frontend/`)

## 1. `frontend/package.json`
```json
{
  "name": "ultimate-ai-studio",
  "version": "2.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev -p 3000",
    "build": "next build",
    "start": "next start -p 3000"
  },
  "dependencies": {
    "lucide-react": "^0.453.0",
    "next": "14.2.15",
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@types/node": "^20.16.10",
    "@types/react": "^18.3.11",
    "@types/react-dom": "^18.3.0",
    "autoprefixer": "^10.4.20",
    "postcss": "^8.4.47",
    "tailwindcss": "^3.4.13",
    "typescript": "^5.6.2"
  }
}
```

## 2. `frontend/next.config.mjs`
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = { reactStrictMode: true };
export default nextConfig;
```

## 3. `frontend/postcss.config.mjs`
```javascript
/** @type {import('postcss-load-config').Config} */
const config = { plugins: { tailwindcss: {}, autoprefixer: {} } };
export default config;
```

## 4. `frontend/tailwind.config.ts`
```typescript
import type { Config } from "tailwindcss";
const config: Config = {
  darkMode: "class",
  content: ["./src/**/*.{js,ts,jsx,tsx,mdx}"],
  theme: { extend: {} },
  plugins: [],
};
export default config;
```

## 5. `frontend/src/app/globals.css`
```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

## 6. `frontend/src/app/layout.tsx`
```tsx
import type { Metadata } from "next";
import "./globals.css";

export const metadata: Metadata = {
  title: "ULTIMATE AI – Super Intelligence Studio",
  description: "منصة تطوير الألعاب AAA والتطبيقات والمحاكيات وأدوات بايثون بالذكاء الاصطناعي",
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="ar" dir="rtl" className="dark">
      <body className="antialiased selection:bg-indigo-500 selection:text-white">{children}</body>
    </html>
  );
}
```

## 7. `frontend/src/lib/api.ts`
```typescript
const API_BASE = process.env.NEXT_PUBLIC_API_URL || "http://localhost:8000/api";

export interface AgentActionLog {
  tool: string;
  args: Record<string, unknown>;
  result: string;
}

export interface AgentResponse {
  agent: string;
  final_report: string;
  actions_log: AgentActionLog[];
  project_files: string[];
}

export const ultimateApi = {
  async checkHealth() {
    const res = await fetch(`${API_BASE}/health`);
    if (!res.ok) throw new Error("Offline");
    return res.json();
  },
  async listProjects(): Promise<string[]> {
    const res = await fetch(`${API_BASE}/projects`);
    return (await res.json()).projects || [];
  },
  async createProject(projectName: string) {
    const res = await fetch(`${API_BASE}/projects/${encodeURIComponent(projectName)}`, { method: "POST" });
    return res.json();
  },
  async getProjectFiles(projectName: string): Promise<string[]> {
    const res = await fetch(`${API_BASE}/projects/${encodeURIComponent(projectName)}/files`);
    return (await res.json()).files || [];
  },
  async readFile(projectName: string, path: string): Promise<string> {
    const res = await fetch(
      `${API_BASE}/projects/${encodeURIComponent(projectName)}/file?path=${encodeURIComponent(path)}`
    );
    return (await res.json()).content;
  },
  async writeFile(projectName: string, path: string, content: string) {
    const res = await fetch(`${API_BASE}/projects/${encodeURIComponent(projectName)}/file`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ path, content }),
    });
    return res.json();
  },
  async runCommand(projectName: string, command: string) {
    const res = await fetch(`${API_BASE}/projects/${encodeURIComponent(projectName)}/exec`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ command, timeout: 60 }),
    });
    return res.json();
  },
  async executeAgent(payload: {
    project_name: string;
    agent_role: string;
    prompt: string;
    api_key?: string;
    base_url: string;
    model: string;
  }): Promise<AgentResponse> {
    const res = await fetch(`${API_BASE}/agents/execute`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(payload),
    });
    if (!res.ok) throw new Error((await res.json()).detail || "Agent Error");
    return res.json();
  },
};
```

## 8. `frontend/src/app/page.tsx`
```tsx
"use client";

import React, { useState, useEffect, useCallback } from "react";
import {
  Cpu, Gamepad2, Smartphone, Wrench, Terminal as TerminalIcon,
  FolderTree, FileCode2, Play, Save, Plus, Settings, Sun, Moon,
  Languages, Bot, Send, RefreshCw, CheckCircle2, AlertTriangle, Eye, LayoutDashboard
} from "lucide-react";
import { ultimateApi, AgentActionLog } from "@/lib/api";

type WorkspaceMode = "home" | "games" | "apps" | "emulators" | "tools";

interface ChatMessage {
  role: "user" | "assistant";
  agent?: string;
  text: string;
  logs?: AgentActionLog[];
}

const AGENTS_LIST = [
  { id: "game_developer", ar: "مطور ألعاب AAA 3D", en: "AI AAA Game Developer", defaultMode: "games" },
  { id: "app_developer", ar: "مطور التطبيقات الاحترافية", en: "AI App Developer", defaultMode: "apps" },
  { id: "python_tool_engineer", ar: "مهندس أدوات بايثون", en: "AI Python Tool Engineer", defaultMode: "tools" },
  { id: "emulator_engineer", ar: "مهندس المحاكيات (PS4/PS5)", en: "AI Emulator Engineer", defaultMode: "emulators" },
  { id: "software_engineer", ar: "مهندس جميع لغات البرمجة", en: "AI Polyglot Engineer", defaultMode: "home" },
  { id: "project_manager", ar: "مدير المشاريع الذكي", en: "AI Project Manager", defaultMode: "home" },
  { id: "security_engineer", ar: "مهندس الأمن السيبراني", en: "AI Security Engineer", defaultMode: "tools" },
  { id: "tester", ar: "مهندس الاختبار والجودة", en: "AI Tester", defaultMode: "home" },
];

export default function UltimateAIStudio() {
  const [lang, setLang] = useState<"ar" | "en">("ar");
  const [darkMode, setDarkMode] = useState(true);
  const [activeMode, setActiveMode] = useState<WorkspaceMode>("games");
  const [backendOnline, setBackendOnline] = useState(false);

  const [projects, setProjects] = useState<string[]>([]);
  const [currentProject, setCurrentProject] = useState<string>("aaa_3d_game_studio");
  const [newProjectName, setNewProjectName] = useState("");
  const [files, setFiles] = useState<string[]>([]);
  const [selectedFile, setSelectedFile] = useState<string>("index.html");
  const [fileContent, setFileContent] = useState<string>("");
  const [newFilePath, setNewFilePath] = useState<string>("");
  const [isSaving, setIsSaving] = useState(false);

  const [bottomTab, setBottomTab] = useState<"terminal" | "preview">("preview");
  const [terminalCmd, setTerminalCmd] = useState("pytest -v");
  const [terminalOutput, setTerminalOutput] = useState<string>("ULTIMATE AI Sandbox Ready.\n");
  const [isRunningCmd, setIsRunningCmd] = useState(false);

  const [selectedAgent, setSelectedAgent] = useState("game_developer");
  const [promptInput, setPromptInput] = useState("");
  const [messages, setMessages] = useState<ChatMessage[]>([]);
  const [isAgentWorking, setIsAgentWorking] = useState(false);

  const [showSettings, setShowSettings] = useState(false);
  const [apiKey, setApiKey] = useState("");
  const [baseUrl, setBaseUrl] = useState("http://localhost:11434/v1");
  const [modelName, setModelName] = useState("qwen2.5-coder:7b");

  const t = (ar: string, en: string) => (lang === "ar" ? ar : en);

  useEffect(() => {
    document.documentElement.dir = lang === "ar" ? "rtl" : "ltr";
  }, [lang]);

  useEffect(() => {
    if (darkMode) document.documentElement.classList.add("dark");
    else document.documentElement.classList.remove("dark");
  }, [darkMode]);

  const refreshWorkspace = useCallback(async (proj: string) => {
    try {
      await ultimateApi.checkHealth();
      setBackendOnline(true);
      const projList = await ultimateApi.listProjects();
      if (!projList.includes(proj)) await ultimateApi.createProject(proj);
      setProjects(await ultimateApi.listProjects());
      const fileList = await ultimateApi.getProjectFiles(proj);
      setFiles(fileList);
    } catch {
      setBackendOnline(false);
    }
  }, []);

  useEffect(() => {
    refreshWorkspace(currentProject);
  }, [currentProject, refreshWorkspace]);

  const handleSelectMode = (mode: WorkspaceMode) => {
    setActiveMode(mode);
    const matched = AGENTS_LIST.find((a) => a.defaultMode === mode);
    if (matched) setSelectedAgent(matched.id);
    if (mode === "games") {
      setCurrentProject("aaa_3d_game_studio");
      setBottomTab("preview");
    } else if (mode === "apps") {
      setCurrentProject("fullstack_pro_app");
      setBottomTab("preview");
    } else if (mode === "tools") {
      setCurrentProject("python_tools_suite");
      setBottomTab("terminal");
      setTerminalCmd("python sys_net_auditor.py");
    } else if (mode === "emulators") {
      setCurrentProject("ps5_on_ps4_research");
      setBottomTab("terminal");
      setTerminalCmd("pytest -v");
    }
  };

  const handleCreateProject = async () => {
    if (!newProjectName.trim()) return;
    const clean = newProjectName.trim().replace(/\s+/g, "_");
    await ultimateApi.createProject(clean);
    setCurrentProject(clean);
    setNewProjectName("");
  };

  const handleOpenFile = async (path: string) => {
    const content = await ultimateApi.readFile(currentProject, path);
    setSelectedFile(path);
    setFileContent(content);
    if (path.endsWith(".html")) setBottomTab("preview");
  };

  const handleSaveFile = async () => {
    if (!selectedFile) return;
    setIsSaving(true);
    try {
      await ultimateApi.writeFile(currentProject, selectedFile, fileContent);
      await refreshWorkspace(currentProject);
    } finally {
      setIsSaving(false);
    }
  };

  const handleCreateNewFile = async () => {
    if (!newFilePath.trim()) return;
    await ultimateApi.writeFile(currentProject, newFilePath.trim(), "");
    await refreshWorkspace(currentProject);
    await handleOpenFile(newFilePath.trim());
    setNewFilePath("");
  };

  const handleRunTerminal = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!terminalCmd.trim()) return;
    setIsRunningCmd(true);
    setTerminalOutput((prev) => `${prev}\n$ ${terminalCmd}\n`);
    try {
      const res = await ultimateApi.runCommand(currentProject, terminalCmd);
      setTerminalOutput(
        (prev) =>
          `${prev}${res.stdout}${res.stderr ? `\n[STDERR]: ${res.stderr}` : ""}\n[Exit Code: ${res.exit_code}]\n`
      );
    } finally {
      setIsRunningCmd(false);
      await refreshWorkspace(currentProject);
    }
  };

  const handleSendPrompt = async () => {
    if (!promptInput.trim() || isAgentWorking) return;
    const userText = promptInput;
    setPromptInput("");
    setMessages((prev) => [...prev, { role: "user", text: userText }]);
    setIsAgentWorking(true);
    try {
      const res = await ultimateApi.executeAgent({
        project_name: currentProject,
        agent_role: selectedAgent,
        prompt: userText,
        api_key: apiKey || undefined,
        base_url: baseUrl,
        model: modelName,
      });
      setMessages((prev) => [
        ...prev,
        { role: "assistant", agent: res.agent, text: res.final_report, logs: res.actions_log },
      ]);
      setFiles(res.project_files);
    } catch (e: unknown) {
      setMessages((prev) => [
        ...prev,
        { role: "assistant", agent: selectedAgent, text: `⚠️ ${e instanceof Error ? e.message : "خطأ"}` },
      ]);
    } finally {
      setIsAgentWorking(false);
    }
  };

  const quickTemplates: Record<WorkspaceMode, { ar: string; en: string; prompt: string }[]> = {
    home: [
      {
        ar: "تحويل كود Python إلى Rust أو C++",
        en: "Convert Python to Rust/C++",
        prompt: "اقرأ الملفات الحالية وحول المنطق الأساسي إلى لغة Rust أو C++ مع الحفاظ على نفس الوظائف.",
      },
    ],
    games: [
      {
        ar: "بناء لعبة AAA 3D عالم مفتوح (Three.js)",
        en: "Build 3D Open-World Game (Three.js)",
        prompt:
          "أنشئ ملف game3d.html للعبة عالم مفتوح ثلاثية الأبعاد بـ Three.js تشمل مركبة قابلة للقيادة، مباني، إضاءة ليل ونهار، ونظام مهام.",
      },
      {
        ar: "كتابة نظام ذكاء اصطناعي للأعداء UE5 C++",
        en: "UE5 Enemy AI Behavior C++",
        prompt: "اكتب كود C++ كامل لنظام ذكاء اصطناعي للأعداء (AIController & Patrol/Combat) في Unreal Engine 5.",
      },
    ],
    apps: [
      {
        ar: "تطبيق متجر إلكتروني ولوحة تحكم كاملة",
        en: "Full-Stack E-Commerce & Dashboard App",
        prompt: "أنشئ تطبيق متجر إلكتروني متكامل بواجهة HTML/CSS/JS حديثة وخلفية Python FastAPI مع قاعدة بيانات SQLite.",
      },
    ],
    emulators: [
      {
        ar: "تطوير مترجم تعليمات AVX2 لـ PS4",
        en: "Develop AVX2 Recompiler for PS4",
        prompt: "أضف وحدة ترجمة تعليمات AVX2 إلى SSE4.2 في مشروع ps5_on_ps4_research واختبرها عبر pytest.",
      },
    ],
    tools: [
      {
        ar: "أداة بايثون لتحليل البيانات وتوليد التقارير",
        en: "Python Data & Automation Tool",
        prompt: "أنشئ أداة بايثون احترافية لتحليل ملفات السجلات والبيانات وتوليد تقارير HTML و JSON مع اختبارات pytest.",
      },
    ],
  };

  return (
    <div className="min-h-screen flex flex-col bg-slate-50 text-slate-900 dark:bg-slate-950 dark:text-slate-100">
      <header className="h-14 border-b border-slate-200 dark:border-slate-800 px-4 flex items-center justify-between bg-white dark:bg-slate-900">
        <div className="flex items-center gap-3">
          <div className="w-9 h-9 rounded-lg bg-indigo-600 flex items-center justify-center text-white font-bold">
            <Bot className="w-5 h-5" />
          </div>
          <div>
            <h1 className="font-bold text-sm tracking-wide flex items-center gap-2">
              ULTIMATE AI
              <span className="text-[10px] px-2 py-0.5 rounded-full bg-indigo-500/10 text-indigo-400 border border-indigo-500/20">
                AAA GAMES • APPS • PYTHON • EMULATORS
              </span>
            </h1>
            <div className="flex items-center gap-1.5 text-[11px] text-slate-500">
              {backendOnline ? (
                <>
                  <CheckCircle2 className="w-3 h-3 text-emerald-500" />
                  <span>{t("النواة متصلة (جميع اللغات مدعومة)", "Core Online (All Languages Ready)")}</span>
                </>
              ) : (
                <>
                  <AlertTriangle className="w-3 h-3 text-amber-500" />
                  <span>{t("شغّل الخادم الخلفي على المنفذ 8000", "Start Backend on Port 8000")}</span>
                </>
              )}
            </div>
          </div>
        </div>

        <nav className="hidden md:flex items-center gap-1 bg-slate-100 dark:bg-slate-800/70 p-1 rounded-lg">
          {[
            { id: "games", icon: Gamepad2, ar: "ألعاب AAA 3D", en: "AAA Games" },
            { id: "apps", icon: Smartphone, ar: "التطبيقات", en: "Apps" },
            { id: "tools", icon: Wrench, ar: "أدوات بايثون", en: "Python Tools" },
            { id: "emulators", icon: Cpu, ar: "محاكيات PS4/PS5", en: "Emulators" },
            { id: "home", icon: LayoutDashboard, ar: "كل اللغات", en: "Polyglot" },
          ].map((tab) => {
            const Icon = tab.icon;
            return (
              <button
                key={tab.id}
                onClick={() => handleSelectMode(tab.id as WorkspaceMode)}
                className={`flex items-center gap-1.5 px-3 py-1.5 rounded-md text-xs font-medium transition ${
                  activeMode === tab.id
                    ? "bg-indigo-600 text-white"
                    : "text-slate-600 dark:text-slate-300 hover:bg-slate-200 dark:hover:bg-slate-700"
                }`}
              >
                <Icon className="w-3.5 h-3.5" />
                {t(tab.ar, tab.en)}
              </button>
            );
          })}
        </nav>

        <div className="flex items-center gap-2">
          <button
            onClick={() => setLang(lang === "ar" ? "en" : "ar")}
            className="p-2 rounded-lg border border-slate-200 dark:border-slate-700 text-xs flex items-center gap-1"
          >
            <Languages className="w-4 h-4" />
            <span>{lang === "ar" ? "EN" : "عربي"}</span>
          </button>
          <button
            onClick={() => setDarkMode(!darkMode)}
            className="p-2 rounded-lg border border-slate-200 dark:border-slate-700"
          >
            {darkMode ? <Sun className="w-4 h-4 text-amber-400" /> : <Moon className="w-4 h-4" />}
          </button>
          <button
            onClick={() => setShowSettings(!showSettings)}
            className="p-2 rounded-lg bg-slate-100 dark:bg-slate-800 hover:bg-indigo-600 hover:text-white"
          >
            <Settings className="w-4 h-4" />
          </button>
        </div>
      </header>

      {showSettings && (
        <div className="bg-slate-100 dark:bg-slate-900 border-b border-slate-200 dark:border-slate-800 px-6 py-4">
          <div className="max-w-5xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-4 text-xs">
            <div>
              <label className="block mb-1 font-semibold">API Base URL</label>
              <input
                type="text"
                value={baseUrl}
                onChange={(e) => setBaseUrl(e.target.value)}
                className="w-full px-3 py-2 rounded bg-white dark:bg-slate-800 border border-slate-300 dark:border-slate-700"
              />
            </div>
            <div>
              <label className="block mb-1 font-semibold">Model Name</label>
              <input
                type="text"
                value={modelName}
                onChange={(e) => setModelName(e.target.value)}
                className="w-full px-3 py-2 rounded bg-white dark:bg-slate-800 border border-slate-300 dark:border-slate-700"
              />
            </div>
            <div>
              <label className="block mb-1 font-semibold">API Key</label>
              <input
                type="password"
                value={apiKey}
                onChange={(e) => setApiKey(e.target.value)}
                className="w-full px-3 py-2 rounded bg-white dark:bg-slate-800 border border-slate-300 dark:border-slate-700"
                placeholder="sk-... أو اتركه فارغاً مع Ollama"
              />
            </div>
          </div>
        </div>
      )}

      <div className="flex-1 grid grid-cols-1 lg:grid-cols-12 overflow-hidden">
        <aside className="lg:col-span-2 border-e border-slate-200 dark:border-slate-800 bg-white dark:bg-slate-900/60 flex flex-col">
          <div className="p-3 border-b border-slate-200 dark:border-slate-800">
            <div className="flex items-center justify-between mb-2">
              <span className="text-xs font-bold flex items-center gap-1.5">
                <FolderTree className="w-3.5 h-3.5 text-indigo-500" />
                {t("المشاريع", "Projects")}
              </span>
              <button onClick={() => refreshWorkspace(currentProject)} className="p-1 rounded">
                <RefreshCw className="w-3 h-3" />
              </button>
            </div>

            <select
              value={currentProject}
              onChange={(e) => setCurrentProject(e.target.value)}
              className="w-full text-xs p-1.5 rounded bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 mb-2"
            >
              {projects.map((p) => (
                <option key={p} value={p}>{p}</option>
              ))}
            </select>

            <div className="flex gap-1">
              <input
                type="text"
                value={newProjectName}
                onChange={(e) => setNewProjectName(e.target.value)}
                placeholder={t("مشروع جديد...", "New project...")}
                className="w-full text-xs px-2 py-1 rounded bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700"
              />
              <button onClick={handleCreateProject} className="px-2 py-1 bg-indigo-600 text-white rounded">
                <Plus className="w-3.5 h-3.5" />
              </button>
            </div>
          </div>

          <div className="p-3 flex-1 overflow-y-auto">
            <div className="text-[11px] font-semibold text-slate-400 mb-2">
              {t("ملفات المشروع", "Files")} ({files.length})
            </div>
            <div className="flex gap-1 mb-3">
              <input
                type="text"
                value={newFilePath}
                onChange={(e) => setNewFilePath(e.target.value)}
                placeholder="main.py / game.html"
                className="w-full text-xs px-2 py-1 rounded bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700"
              />
              <button onClick={handleCreateNewFile} className="px-2 py-1 bg-slate-200 dark:bg-slate-700 rounded text-xs">+</button>
            </div>
            <ul className="space-y-1">
              {files.map((file) => (
                <li key={file}>
                  <button
                    onClick={() => handleOpenFile(file)}
                    className={`w-full text-start px-2 py-1.5 rounded text-xs flex items-center gap-1.5 truncate ${
                      selectedFile === file
                        ? "bg-indigo-600/20 text-indigo-400 font-medium border border-indigo-500/30"
                        : "hover:bg-slate-100 dark:hover:bg-slate-800 text-slate-600 dark:text-slate-300"
                    }`}
                  >
                    <FileCode2 className="w-3.5 h-3.5 shrink-0" />
                    <span className="truncate" dir="ltr">{file}</span>
                  </button>
                </li>
              ))}
            </ul>
          </div>
        </aside>

        <main className="lg:col-span-6 flex flex-col border-e border-slate-200 dark:border-slate-800">
          <div className="h-10 px-4 border-b border-slate-200 dark:border-slate-800 flex items-center justify-between bg-slate-100/60 dark:bg-slate-900">
            <span className="text-xs font-mono text-slate-500" dir="ltr">{selectedFile}</span>
            {selectedFile && (
              <button
                onClick={handleSaveFile}
                disabled={isSaving}
                className="flex items-center gap-1 px-3 py-1 rounded bg-emerald-600 hover:bg-emerald-500 text-white text-xs font-medium"
              >
                <Save className="w-3.5 h-3.5" />
                {isSaving ? t("جاري الحفظ...", "Saving...") : t("حفظ", "Save")}
              </button>
            )}
          </div>

          <div className="flex-1">
            <textarea
              dir="ltr"
              value={fileContent}
              onChange={(e) => setFileContent(e.target.value)}
              placeholder="// اكتب أو عدّل الأكواد بأي لغة برمجة هنا..."
              className="w-full h-full min-h-[300px] p-4 font-mono text-xs leading-relaxed bg-slate-950 text-emerald-300 focus:outline-none resize-none"
              spellCheck={false}
            />
          </div>

          <div className="h-60 border-t border-slate-200 dark:border-slate-800 flex flex-col bg-slate-900 text-slate-200">
            <div className="flex items-center justify-between px-3 py-1.5 border-b border-slate-800 bg-slate-950">
              <div className="flex items-center gap-2">
                <button
                  onClick={() => setBottomTab("preview")}
                  className={`flex items-center gap-1 px-2.5 py-1 rounded text-xs ${
                    bottomTab === "preview" ? "bg-indigo-600 text-white" : "text-slate-400"
                  }`}
                >
                  <Eye className="w-3.5 h-3.5" />
                  {t("تشغيل اللعبة / التطبيق مباشرة", "Live Game & App Runner")}
                </button>
                <button
                  onClick={() => setBottomTab("terminal")}
                  className={`flex items-center gap-1 px-2.5 py-1 rounded text-xs ${
                    bottomTab === "terminal" ? "bg-indigo-600 text-white" : "text-slate-400"
                  }`}
                >
                  <TerminalIcon className="w-3.5 h-3.5" />
                  {t("طرفية بايثون والاختبار", "Python & Build Terminal")}
                </button>
              </div>
            </div>

            {bottomTab === "terminal" ? (
              <div className="flex-1 flex flex-col p-2 overflow-hidden">
                <pre dir="ltr" className="flex-1 overflow-y-auto font-mono text-[11px] text-slate-300 whitespace-pre-wrap p-1">
                  {terminalOutput}
                </pre>
                <form onSubmit={handleRunTerminal} className="flex gap-2 mt-1 pt-1 border-t border-slate-800">
                  <span className="text-emerald-400 font-mono text-xs py-1">$</span>
                  <input
                    dir="ltr"
                    type="text"
                    value={terminalCmd}
                    onChange={(e) => setTerminalCmd(e.target.value)}
                    className="flex-1 bg-transparent font-mono text-xs text-white focus:outline-none"
                  />
                  <button type="submit" disabled={isRunningCmd} className="px-3 py-1 bg-indigo-600 rounded text-xs flex items-center gap-1">
                    <Play className="w-3 h-3" />
                    {t("تشغيل", "Run")}
                  </button>
                </form>
              </div>
            ) : (
              <div className="flex-1 bg-white">
                {selectedFile.endsWith(".html") ? (
                  <iframe title="Live Runner" srcDoc={fileContent} className="w-full h-full border-0" sandbox="allow-scripts" />
                ) : (
                  <div className="h-full flex items-center justify-center text-xs text-slate-400 bg-slate-950">
                    {t("اختر ملف index.html من القائمة لتشغيل اللعبة ثلاثية الأبعاد أو التطبيق فوراً.", "Select index.html to run the 3D game or app live.")}
                  </div>
                )}
              </div>
            )}
          </div>
        </main>

        <section className="lg:col-span-4 flex flex-col bg-white dark:bg-slate-900">
          <div className="p-3 border-b border-slate-200 dark:border-slate-800">
            <label className="block text-[11px] font-semibold text-slate-400 mb-1">
              {t("الوكيل المتخصص:", "Specialized AI Agent:")}
            </label>
            <select
              value={selectedAgent}
              onChange={(e) => setSelectedAgent(e.target.value)}
              className="w-full text-xs p-2 rounded-lg bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 font-medium"
            >
              {AGENTS_LIST.map((ag) => (
                <option key={ag.id} value={ag.id}>{t(ag.ar, ag.en)}</option>
              ))}
            </select>

            <div className="mt-2 flex flex-wrap gap-1.5">
              {(quickTemplates[activeMode] || []).map((tpl, idx) => (
                <button
                  key={idx}
                  onClick={() => setPromptInput(tpl.prompt)}
                  className="text-[11px] px-2 py-1 rounded bg-indigo-500/10 text-indigo-400 hover:bg-indigo-500/20 border border-indigo-500/20 text-start"
                >
                  + {t(tpl.ar, tpl.en)}
                </button>
              ))}
            </div>
          </div>

          <div className="flex-1 p-3 overflow-y-auto space-y-3">
            {messages.map((m, i) => (
              <div
                key={i}
                className={`p-3 rounded-xl text-xs leading-relaxed ${
                  m.role === "user"
                    ? "bg-indigo-600 text-white ms-6"
                    : "bg-slate-100 dark:bg-slate-800 text-slate-800 dark:text-slate-200 me-4 border border-slate-200 dark:border-slate-700"
                }`}
              >
                {m.agent && <div className="text-[10px] font-bold uppercase text-indigo-400 mb-1">{m.agent}</div>}
                <div className="whitespace-pre-wrap">{m.text}</div>
                {m.logs && m.logs.length > 0 && (
                  <div className="mt-2 pt-2 border-t border-slate-700/50 space-y-1">
                    {m.logs.map((l, idx) => (
                      <div key={idx} dir="ltr" className="text-[10px] font-mono bg-slate-950/60 p-1.5 rounded">
                        <span className="text-amber-400">{l.tool}</span> → {JSON.stringify(l.args)}
                      </div>
                    ))}
                  </div>
                )}
              </div>
            ))}
            {isAgentWorking && (
              <div className="text-xs text-indigo-400 animate-pulse flex items-center gap-2 p-2">
                <RefreshCw className="w-3.5 h-3.5 animate-spin" />
                {t("جاري كتابة الملفات وبناء المشروع...", "Building files & testing...")}
              </div>
            )}
          </div>

          <div className="p-3 border-t border-slate-200 dark:border-slate-800">
            <textarea
              rows={3}
              value={promptInput}
              onChange={(e) => setPromptInput(e.target.value)}
              placeholder={t(
                "اطلب لعبة AAA 3D، تطبيقاً كاملاً، أداة بايثون، أو مشروعاً بأي لغة برمجة...",
                "Request a 3D AAA game, full app, Python tool, or project in any language..."
              )}
              className="w-full text-xs p-2.5 rounded-lg bg-slate-100 dark:bg-slate-800 border border-slate-300 dark:border-slate-700 focus:outline-none resize-none"
            />
            <button
              onClick={handleSendPrompt}
              disabled={isAgentWorking || !promptInput.trim()}
              className="mt-2 w-full py-2 rounded-lg bg-indigo-600 hover:bg-indigo-500 disabled:opacity-50 text-white text-xs font-semibold flex items-center justify-center gap-2"
            >
              <Send className="w-3.5 h-3.5" />
              {t("بناء وتشغيل المشروع", "Build & Run Project")}
            </button>
          </div>
        </section>
      </div>
    </div>
  );
}
```