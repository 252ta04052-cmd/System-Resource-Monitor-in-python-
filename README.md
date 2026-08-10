def get_size(bytes):
    """Convert bytes into a readable format."""
    for unit in ["B", "KB", "MB", "GB", "TB"]:
        if bytes < 1024:
            return f"{bytes:.2f} {unit}"
        bytes /= 1024

    return f"{bytes:.2f} PB"


def display_system_info():
    print("=" * 50)
    print("          🖥️ SYSTEM RESOURCE MONITOR")
    print("=" * 50)

    print(f"Operating System : {platform.system()}")
    print(f"System Version   : {platform.version()}")
    print(f"Machine          : {platform.machine()}")
    print(f"Processor        : {platform.processor()}")

    print("-" * 50)
    
