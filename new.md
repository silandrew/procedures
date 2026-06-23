# =============================================
# Starship Configuration
# =============================================

format = """$directory$git_branch$git_status$kubernetes$character"""

# Directory (shows current folder)
[directory]
truncation_length = 3
format = "[$path]($style) "

# Git Branch
[git_branch]
format = "[$branch]($style) "
style = "bold purple"

[git_status]
format = "([ $all_status]($style) )"
style = "bold red"

# Kubernetes Context
[kubernetes]
format = "[$symbol$context( \($namespace\))]($style) "
style = "bold cyan"
symbol = "☸ "

# Only show kubernetes when in a folder with k8s files or context is set
disabled = false

# Character (prompt symbol)
[character]
success_symbol = "[➜](bold green)"
error_symbol = "[✗](bold red)"


echo 'eval "$(starship init bash)"' >> ~/.bashrc
