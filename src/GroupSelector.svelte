<script>
	export let formEduData;
	export let selectedGroup;
	export let loadingSchedule;
	export let onGroupSelect;
	
	// Вместо expandedForms и expandedCurs используем новую логику
	export let openedFormId = null; // ID открытой формы
	export let openedCursByForm = {}; // Открытые курсы по формам
	export let toggleForm;
	export let toggleCurs;
</script>

<div class="tree-container">
	{#each formEduData as form}
		<div class="tree-node">
			<div class="folder" on:click={() => toggleForm(form.FormEdu_ID)}>
				<span class="arrow">{openedFormId === form.FormEdu_ID ? '▼' : '▶'}</span>
				<span class="folder-name">{form.FormEduName}</span>
			</div>
			
			{#if openedFormId === form.FormEdu_ID}
				<div class="nested">
					{#each form.arr as cursItem}
						<div class="tree-node">
							<div class="folder" on:click={() => toggleCurs(form.FormEdu_ID, cursItem.Curs)}>
								<span class="arrow">{openedCursByForm[form.FormEdu_ID] === cursItem.Curs ? '▼' : '▶'}</span>
								<span class="folder-name">Курс {cursItem.Curs}</span>
							</div>
							
							{#if openedCursByForm[form.FormEdu_ID] === cursItem.Curs}
								<div class="nested">
									{#each cursItem.arr as group}
										<div 
											class="group-item {selectedGroup?.GS_ID === group.GS_ID ? 'selected' : ''}"
											on:click={() => onGroupSelect(group)}
										>
											{group.GSName}
											{#if loadingSchedule && selectedGroup?.GS_ID === group.GS_ID}
												<span class="loading">Загрузка...</span>
											{/if}
										</div>
									{/each}
								</div>
							{/if}
						</div>
					{/each}
				</div>
			{/if}
		</div>
	{/each}
</div>

<style>
	/* VK-стиль для селектора групп */
	.tree-container {
		background: transparent;
		padding: 0;
		box-shadow: none;
		border: none;
	}

	.tree-node {
		margin: 2px 0;
	}

	.folder {
		cursor: pointer;
		padding: 10px 12px;
		border-radius: 8px;
		display: flex;
		align-items: center;
		gap: 8px;
		transition: background-color 0.2s;
		color: #1c1e21;
		font-size: 14px;
		margin: 2px 0;
	}

	.folder:hover {
		background-color: #e5e9f0;
	}

	.arrow {
		font-size: 14px;
		width: 20px;
		text-align: center;
		color: #818c99;
		transition: transform 0.2s;
	}

	.folder-name {
		font-weight: 500;
		color: #1c1e21;
	}

	.nested {
		margin-left: 16px;
		padding-left: 12px;
		border-left: 2px solid #e7e8ec;
	}

	.group-item {
		cursor: pointer;
		padding: 10px 12px;
		border-radius: 8px;
		margin: 2px 0;
		transition: all 0.2s;
		display: flex;
		justify-content: space-between;
		align-items: center;
		font-size: 14px;
		color: #1c1e21;
		background-color: transparent;
	}

	.group-item:hover {
		background-color: #e5e9f0;
	}

	.group-item.selected {
		background-color: #2680eb;
		color: white;
		font-weight: 500;
	}

	.group-item.selected:hover {
		background-color: #1f6bc0;
	}

	.loading {
		font-size: 12px;
		color: #818c99;
		font-style: normal;
		background: rgba(255, 255, 255, 0.2);
		padding: 2px 8px;
		border-radius: 12px;
	}

	/* Специально для выбранного элемента */
	.group-item.selected .loading {
		color: rgba(255, 255, 255, 0.9);
	}

	/* Мобильные стили - обновленные */
	@media (max-width: 500px) {
		.tree-container {
			padding: 0;
		}

		.folder {
			padding: 14px 12px;
			font-size: 15px;
		}

		.folder-name {
			font-size: 15px;
		}

		.group-item {
			padding: 14px 12px;
			font-size: 15px;
			margin: 3px 0;
		}

		.arrow {
			font-size: 16px;
			width: 24px;
		}

		.nested {
			margin-left: 12px;
			padding-left: 10px;
		}

		.loading {
			font-size: 12px;
			padding: 3px 10px;
		}
	}

	/* Для очень маленьких экранов */
	@media (max-width: 350px) {
		.folder {
			padding: 12px 10px;
			font-size: 14px;
		}

		.group-item {
			padding: 12px 10px;
			font-size: 14px;
		}

		.nested {
			margin-left: 8px;
			padding-left: 8px;
		}
	}
</style>