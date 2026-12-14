import requests

# Defina aqui os links brutos ou repositórios públicos que você deseja monitorar
FONTES_CANAIS = [
    {"name": "Globo RJ (Aberto)", "url": "https://exemplo.com", "group": "Abertos"},
    {"name": "CNN Brasil", "url": "https://exemplo.com", "group": "Notícias"},
]

def verificar_link(url):
    try:
        # Testa o link rapidamente (timeout de 3 segundos)
        resposta = requests.head(url, timeout=3, allow_redirects=True)
        return resposta.status_code == 200
    except:
        return False

def criar_m3u():
    linhas_m3u = ["#EXTM3U\n"]
    
    for canal in FONTES_CANAIS:
        print(f"Testando: {canal['name']}...")
        if verificar_link(canal['url']):
            linhas_m3u.append(f'#EXTINF:-1 tvg-id="" tvg-logo="" group-title="{canal["group"]}",{canal["name"]}\n')
            linhas_m3u.append(f'{canal["url"]}\n')
            print("👉 [ON] Canal adicionado.")
        else:
            print("❌ [OFF] Link quebrado e removido.")
            
    # Salva o arquivo final
    with open("lista_automatica.m3u", "w", encoding="utf-8") as f:
        f.writelines(linhas_m3u)

if __name__ == "__main__":
    criar_m3u()
