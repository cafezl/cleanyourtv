<p align="center">
  <a href="https://github.com/Gathin23/cleanyourtv"><img src="docs/banner.png" alt="CleanYourTV — guia comunitário em português brasileiro" width="800"></a>
</p>

<h1 align="center">CleanYourTV em português brasileiro 🇧🇷</h1>

<p align="center">
  <a href="README.pt-BR.md">📘 Guia completo em PT-BR</a> ·
  <a href="https://github.com/Gathin23/cleanyourtv">🧰 Projeto original</a> ·
  <a href="LICENSE">📄 Licença</a>
</p>

> Este é um fork comunitário para facilitar a navegação em português. O projeto original é mantido em <a href="https://github.com/Gathin23/cleanyourtv">Gathin23/cleanyourtv</a>; este fork não é oficial nem tem vínculo com seus mantenedores.

O **CleanYourTV** ajuda a organizar Android TV e Google TV usando ADB pela rede. Ele faz backup, desativa pacotes selecionados e pode instalar um launcher alternativo. Os pacotes são desativados, não apagados, e há instruções para reverter as alterações. **Não precisa de root, flash de firmware ou cabo USB.**

## Compatibilidade

O projeto é feito para dispositivos com **Android TV ou Google TV**. TVs **Samsung com Tizen** não são compatíveis com o ADB e o launcher do CleanYourTV. LG webOS, Roku e outros sistemas que não usam Android também ficam fora do suporte. Confira a lista e as instruções para o modelo exato antes de começar: [TVs compatíveis](README.pt-BR.md#tvs-compat%C3%ADveis).

## Comece por aqui

- [Guia completo em português brasileiro](README.pt-BR.md)
- [Início rápido](README.pt-BR.md#in%C3%ADcio-r%C3%A1pido)
- [Execução manual](README.pt-BR.md#fazendo-manualmente)
- [Restauração](README.pt-BR.md#restaurando-sua-tv)
- [Temas incluídos](themes/)
- [Como contribuir](CONTRIBUTING.md)
- [Projeto original e atualizações](https://github.com/Gathin23/cleanyourtv)

## O que você vai encontrar

| Pasta ou arquivo | Conteúdo |
| --- | --- |
| `launcher/` | Código do launcher para a tela inicial |
| `tools/` | Ferramentas de ADB, backup, aplicação e restauração |
| `examples/` | Listas de referência organizadas por dispositivo |
| `themes/` | Temas e configurações visuais |
| `docs/` | Documentação complementar |
| `README.pt-BR.md` | Guia detalhado em português brasileiro |

## Antes de executar

1. Confirme que o sistema da sua TV é compatível e leia as instruções do modelo.
2. Confira os pacotes da lista; não desative um aplicativo só porque o nome parece desconhecido.
3. Faça e guarde o backup indicado pelo projeto antes de aplicar alterações.
4. Siga as etapas com calma e deixe o procedimento de restauração à mão.

Desativar um pacote necessário pode afetar funções da TV. Leia os scripts e mantenha um caminho de restauração acessível.

## Outra opção de personalização

O [Matcher](https://github.com/ryslavy/matcher) é um projeto independente construído sobre o CleanYourTV. O [post da versão 1.2.2](https://www.reddit.com/r/cleanyourtv/comments/1yaiasx/matcher_v122_opensource_liquid_glass_android_tv/) destaca estilos Liquid Glass, três opções de brilho do dock, fontes configuráveis por tema e um filtro para complementos em Recentes.

Esses recursos pertencem ao Matcher e não vêm instalados neste fork. Antes de experimentar, confira as instruções, a compatibilidade e a licença no repositório dele.

## Créditos e licença

O código e a documentação vêm do projeto [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv), de seus autores e contribuidores. Este fork preserva os créditos e os arquivos de licença do upstream. Consulte [LICENSE](LICENSE) e as licenças específicas de componentes e recursos antes de redistribuir.

Para mudanças no código e informações atualizadas, confira também o repositório original.
