环境基线：Ubuntu 24.04 + ROCm 7.14（WSL2 需 amdrocm-runtime7.14 + amdrocm-wsl7.14，勿混装旧版 rocdxg-roct）
目标架构：RX 6900 XT (gfx1030)，解压路径请保持为 /usr/local/gromacs
常用最优命令：
gmx mdrun -v -s step7_production.tpr -deffnm step7_production_opt \
  -ntmpi 1 -ntomp 8 -pin off -nstlist 200 \
  -nb gpu -pme gpu -bonded gpu -update gpu
