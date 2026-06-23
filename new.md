format = """$directory$git_branch$git_status$kubernetes$character"""

# Directory
[directory]
truncation_length = 3
format = "[$path]($style) "

# Git Branch + Status
[git_branch]
format = "[$branch]($style) "
style = "bold purple"

[git_status]
format = "([ $all_status]($style) )"
style = "bold red"

# Kubernetes
[kubernetes]
format = "[$symbol$context( \($namespace\))]($style) "
style = "bold cyan"
symbol = "☸ "
disabled = false

# Prompt symbol
[character]
success_symbol = "[➜](bold green)"
error_symbol = "[✗](bold red)"

Save the file and reload Starship:


echo 'eval "$(starship init bash)"' >> ~/.bashrc
