# UI Kit React

Este repositório contém o meu UI Kit pessoal, que uso como base em projetos React.

A ideia é ter componentes reutilizáveis de layout, tipografia, botões, links e imagem, com suporte a responsividade por props para desktop, tablet e mobile.

## Objetivo

- acelerar o desenvolvimento de interfaces
- manter padrão visual entre projetos
- reduzir repetição de estilos
- facilitar manutenção com props tipadas

## Stack

- React
- TypeScript
- styled-components

## Componentes disponíveis

- DivFlex
- DivFlexImage
- DivFlexLogo
- DivContainerText
- ContainerButton
- Button
- LightButton
- Title
- TitleH2
- Texto
- Link
- Img

## Como usar

### 1. Instale as dependências necessárias

```bash
npm install styled-components
npm install -D @types/styled-components
```

### 2. Importe os componentes no seu projeto React

```tsx
import {
  DivFlex,
  DivContainerText,
  Title,
  Texto,
  Button,
  Img,
} from "./uiKit";
```

### 3. Exemplo de tela

```tsx
import React from "react";
import { DivFlex, DivContainerText, Title, Texto, Button, Img } from "./uiKit";

export default function HomePage() {
  return (
    <DivFlex
      width="100%"
      maxWidth="1200px"
      margin="0 auto"
      paddingTotal="24px"
      alignItems="center"
      justifyContent="space-between"
      gap="24px"
      flexDirectionMob="column"
      paddingTotalMob="16px"
    >
      <DivContainerText widthTotal="50%" widthMob="100%" gap="12px" paddingRight="16px">
        <Title fontSize="42px" fontSizeMob="28px" textAlign="left" textAlignMob="center">
          Meu UI Kit React
        </Title>

        <Texto
          fontSize="18px"
          fontSizeMob="15px"
          textAlign="left"
          textAlignMob="center"
          color="#444"
        >
          Componentes reutilizáveis para acelerar a criação de interfaces.
        </Texto>

        <Button
          width="180px"
          height="44px"
          border="none"
          borderRadius="8px"
          backgroundColor="#111"
          color="#fff"
          justifyContent="center"
          alignItems="center"
          hover="#333"
          widthMob="100%"
        >
          Começar
        </Button>
      </DivContainerText>

      <DivFlexImage widthTotal="50%" widthMob="100%" justifyContent="center">
        <Img src="/hero.png" alt="Hero" widthTablet="90%" widthMob="100%" />
      </DivFlexImage>
    </DivFlex>
  );
}
```

## Responsividade

Os componentes seguem a lógica de props por breakpoint:

- Desktop: props padrão
- Tablet: props com sufixo Tablet
- Mobile: props com sufixo Mob

Breakpoints usados no UI kit:

- Tablet: 581px até 1024px
- Mobile: até 580px

## Padrão de nomes

As props usam camelCase para manter consistência com React e TypeScript.

Exemplos:

- justifyContent
- alignItems
- paddingTop
- fontSize
- textAlign
- widthTablet
- fontSizeMob

## Observação

Este UI Kit é pensado para meus projetos React e pode ser adaptado conforme necessidade de cada produto.
