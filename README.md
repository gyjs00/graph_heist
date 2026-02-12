### University of California, Berkeley
### Master of Information and Data Science Program (MIDS)
### w205 - Fundamentals of Data Engineering

* Year: 2025
* Semester: Fall
* Section: 5
* Instructor: Kevin Crook
* Team Members:
    * Grace Suh
    * Sam Kane
    * Phil Dundas
    * Juba Cochran

---

## Optimizing a Louvre Heist Escape

**Finding Best Heist Route From Louvre**

---

## 1. Repo navigation & context
We took two approaches to solve this question, and then consolidated them. Here is how to navigate our repo:

**Consolidated Approach**
- **code/Merge_Datasets.ipynb** merges the two approaches into a combined dataset
- **code/Shortest_Paths_on_Merge.ipynb** contains the shortest paths algorithms run on the combined datasets

**Distance-Focused SNCF Approach**
- **code/load_clean.ipynb** loads and cleans the raw SNCF dataset
- **code/juba_research_stations_lines.ipynb** contains the data loading, feature engineering, and shortest paths, degree centrality, betweenness centrality, and Dijkstra/A* algorithms run on _only_ the SNCF dataset
- **EntityRelationshipDiagram.mmd** is the Mermaid file that creates the ERD.
- **EntityRelationshipDiagram.png** is the ERD for the SNCF-only dataset.

**Time/Sequence/Geodesic Distance-Focused SNCF-Metro Approach**
- **code/metro_national_1st_attempt/** contains a folder with code, data, and exercise subdirectories for the first attempt at creating CSVs that aligned with the optional coding exercise
- **code/metro_national_1st_attempt/** contains a folder with code, data, and exercise subdirectories for the second attempt at creating CSVs that aligned with the optional coding exercise. This attempt adds stop_id primary keys and is what was ultimately used for the combined approach.


## 2. Repository & Branch Policy

GitHub repo:  
`https://github.com/mids-w205/project-3-jubacochran-uc-berkeley`

**Important:**

- All work happens on the **`project`** branch.
- **Do NOT commit to `main`** (per course instructions).
- We've agreed to do the following:
  1. Pull the latest `project` branch.
  2. Create a short-lived **feature branch** from `project`.
  3. Please Do work on that feature branch.
  4. Pull requests are welcome. For major changes, please open an pull request first to discuss what you're adding.

---

## 3. One-Time Setup Per Machine

You need three tools on every machine:

- Git  
- Git LFS  
- `uv` (Python environment / dependency manager)

## Instructions for w205 aws instance

--From your home directory:(not in the jupyter notebook terminal)

```bash
cd ~
uname -m        # should print: x86_64

# Download Git LFS binary tarball
curl -LO https://github.com/git-lfs/git-lfs/releases/download/v3.5.1/git-lfs-linux-amd64-v3.5.1.tar.gz

# Unpack
tar -xzf git-lfs-linux-amd64-v3.5.1.tar.gz
cd git-lfs-3.5.1

# Install (needs sudo on the course VM)
sudo ./install.sh

# Verify Git LFS is on PATH
command -v git-lfs
git lfs version

# Initialize LFS for this user
git lfs install

#UV instuction block
cd ~

# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Reload shell so uv is on PATH
exec $SHELL

# Verify
uv --version

# Repo install block

cd ~/user/projects
git clone https://github.com/mids-w205/project-3-jubacochran-uc-berkeley.git

cd project-3-jubacochran-uc-berkeley

# IMPORTANT: use the project branch
git checkout project

#Enable lfs for the repo instance

git lfs install
git lfs ls-files    # should list tracked large files (e.g., data/raw/)

# Create python env with uv

uv sync
```

### Instructions for mac

```bash
brew install git git-lfs uv

git --version
git lfs version
uv --version

git lfs install

# ---------------------------
# Clone repo & switch to project branch

cd ~/projects  # or wherever you keep code
git clone https://github.com/mids-w205/project-3-jubacochran-uc-berkeley.git
cd project-3-jubacochran-uc-berkeley

git checkout project

# ---------------------------
# Sync Python env with uv

uv sync

```







