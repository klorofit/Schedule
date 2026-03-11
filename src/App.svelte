<script lang="ts">
	import { onMount, tick } from 'svelte';
	import { GetSchedule, GetGroupSchedule } from './Resource.js';
	import GroupSelector from './GroupSelector.svelte';
	
	let formEduData = $state([]);
	let selectedGroup = $state(null);
	let groupSchedule = $state(null);
	let loading = $state(true);
	let loadingSchedule = $state(false);
	let error = $state(null);

	let todayDate = $state('');
	let scheduleContainer = $state(null);
	let shouldScrollToToday = $state(false);
	
	let openedFormId = $state(null);
	let openedCursByForm = $state({});

	onMount(async () => {
		try {
			const data = await GetSchedule();
			formEduData = data.FormEdu;
			loading = false;
		} catch (err) {
			error = err.message;
			loading = false;
		}
		const today = new Date();
		const day = String(today.getDate()).padStart(2, '0');
		const month = String(today.getMonth() + 1).padStart(2, '0');
		const year = today.getFullYear();
		todayDate = `${day}.${month}.${year}`;
	});

	function toggleForm(formId) {
		if (openedFormId === formId) {
			openedFormId = null;
		} else {
			openedFormId = formId;
		}
	}

	function toggleCurs(formId, curs) {
		const currentOpenedCurs = openedCursByForm[formId];
		
		if (currentOpenedCurs === curs) {
			openedCursByForm[formId] = null;
		} else {
			openedCursByForm[formId] = curs;
		}
		openedCursByForm = { ...openedCursByForm };
	}

	async function onGroupSelect(group) {
		selectedGroup = group;
		loadingSchedule = true;
		groupSchedule = null;
		shouldScrollToToday = true;
		
		try {
			const schedule = await GetGroupSchedule(group.GS_ID);
			groupSchedule = schedule;
		} catch (err) {
			error = err.message;
			groupSchedule = null;
		} finally {
			loadingSchedule = false;
			if (shouldScrollToToday) {
				await tick();
				scrollToToday();
			}
		}
	}

	function scrollToToday() {
		if (!scheduleContainer) return;
		
		const todayElement = scheduleContainer.querySelector('.day-section.today');
		if (todayElement) {
			todayElement.scrollIntoView({ 
				behavior: 'smooth', 
				block: 'center' 
			});
		}
	}

	function getTypeColor(type) {
		const colors = {
			'Лекция': '#2680eb',
			'Практика': '#11a76a',
			'Лабораторная': '#e64646',
			'Семинар': '#a885d9',
			'Курсовая': '#f39c12',
			'Экзамен': '#e67e22',
			'Зачет': '#27ae60'
		};
		return colors[type] || '#818c99';
	}

	function getFormName(group) {
		if (!group || !formEduData) return '';
		// Поиск формы обучения для группы
		for (const form of formEduData) {
			for (const curs of form.arr) {
				const foundGroup = curs.arr.find(g => g.GS_ID === group.GS_ID);
				if (foundGroup) {
					return form.FormEduName;
				}
			}
		}
		return '';
	}
</script>

<div class="app-container">
	<!-- Левая колонка - список групп (1/5 экрана) -->
	<div class="groups-column">
		<div class="groups-header">
			<div class="header-content">
				<svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
					<path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"></path>
					<circle cx="9" cy="7" r="4"></circle>
					<path d="M23 21v-2a4 4 0 0 0-3-3.87"></path>
					<path d="M16 3.13a4 4 0 0 1 0 7.75"></path>
				</svg>
				<h3>Группы</h3>
			</div>
		</div>
		
		<div class="groups-content">
			{#if loading}
				<div class="loading-state">
					<div class="loading-spinner"></div>
					<p>Загрузка групп...</p>
				</div>
			{:else if error}
				<div class="error-state">
					<svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5">
						<circle cx="12" cy="12" r="10"></circle>
						<line x1="12" y1="8" x2="12" y2="12"></line>
						<line x1="12" y1="16" x2="12.01" y2="16"></line>
					</svg>
					<p>Ошибка загрузки</p>
					<span class="error-detail">{error}</span>
				</div>
			{:else}
				<GroupSelector 
					{formEduData}
					{selectedGroup}
					{loadingSchedule}
					{onGroupSelect}
					openedFormId={openedFormId}
					openedCursByForm={openedCursByForm}
					{toggleForm}
					{toggleCurs}
				/>
			{/if}
		</div>
		
		<div class="groups-footer">
			<div class="footer-info">
				<span class="total-groups">
					{formEduData.reduce((total, form) => 
						total + form.arr.reduce((sum, curs) => sum + curs.arr.length, 0), 0
					)} групп
				</span>
			</div>
		</div>
	</div>

	<!-- Правая колонка - расписание (4/5 экрана) -->
	<div class="schedule-column">
		{#if !selectedGroup}
			<div class="welcome-message">
				<svg width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2">
					<rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
					<line x1="16" y1="2" x2="16" y2="6"></line>
					<line x1="8" y1="2" x2="8" y2="6"></line>
					<line x1="3" y1="10" x2="21" y2="10"></line>
					<path d="M8 14h.01"></path>
					<path d="M12 14h.01"></path>
					<path d="M16 14h.01"></path>
					<path d="M8 18h.01"></path>
					<path d="M12 18h.01"></path>
					<path d="M16 18h.01"></path>
				</svg>
				<h2>Расписание студенческих групп</h2>
				<p>Выберите группу слева для просмотра расписания</p>
			</div>
		{:else}
			<div class="schedule-header">
				<div class="header-left">
					<h2>{selectedGroup?.GSName}</h2>
					{#if getFormName(selectedGroup)}
						<span class="form-badge">{getFormName(selectedGroup)}</span>
					{/if}
				</div>
				<div class="header-right">
					<span class="last-update">
						<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
							<circle cx="12" cy="12" r="10"></circle>
							<polyline points="12 6 12 12 16 14"></polyline>
						</svg>
						Обновлено сегодня
					</span>
				</div>
			</div>			
			
			{#if loadingSchedule}
				<div class="loading-state">
					<div class="loading-spinner"></div>
					<p>Загрузка расписания...</p>
				</div>
			{:else if groupSchedule}
				<div class='schedule-info' bind:this={scheduleContainer}>
					{#each groupSchedule.Month as month}
						<div class='month-section'>
							<div class='month-header'>
								<h4 class='month-title'>{month.Name} {month.Numb}</h4>
								<div class='month-stats'>
									<span class='stats-item'>
										<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
											<rect x="3" y="4" width="18" height="18" rx="2" ry="2"></rect>
											<line x1="16" y1="2" x2="16" y2="6"></line>
											<line x1="8" y1="2" x2="8" y2="6"></line>
											<line x1="3" y1="10" x2="21" y2="10"></line>
										</svg>
										{month.Sched.length} дней
									</span>
									<span class='stats-item'>
										<svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
											<circle cx="12" cy="12" r="10"></circle>
											<polyline points="12 6 12 12 16 14"></polyline>
										</svg>
										{month.Sched.reduce((total, day) => total + (day.mainSchedule ? day.mainSchedule.length : 0), 0)} пар
									</span>
								</div>
							</div>
							
							{#each month.Sched as day}
								<div class='day-section {day.datePair === todayDate ? "today" : ""}'>
									<div class='day-header'>
										<div class="day-info">
											<span class='date'>{day.datePair}</span>
											<span class='day-week'>{day.dayWeek}</span>
										</div>
										{#if day.datePair === todayDate}
											<span class="today-badge">Сегодня</span>
										{/if}
									</div>									
									
									{#if day.mainSchedule && day.mainSchedule.length > 0}
										<div class='lessons'>
											{#each day.mainSchedule as lesson, index}
												<div class='lesson'>
													<div class='lesson-time'>
														{lesson.TimeStart}
														{#if lesson.TimeEnd}
															<br><span class="time-end">— {lesson.TimeEnd}</span>
														{/if}
													</div>
													<div class='lesson-content'>
														<div class='subject'>{lesson.SubjName}</div>
														<div class='lesson-details'>
															<span class='lesson-type' style="background: {getTypeColor(lesson.LoadKindSN)}">{lesson.LoadKindSN}</span>
															<span class='teacher'>
																<svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
																	<path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
																	<circle cx="12" cy="7" r="4"></circle>
																</svg>
																{lesson.FIO}
															</span>
															<span class='audience'>
																<svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
																	<path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path>
																	<polyline points="9 22 9 12 15 12 15 22"></polyline>
																</svg>
																{lesson.Aud}
															</span>
														</div>
													</div>
												</div>
											{/each}
										</div>
									{:else}
										<div class='no-lessons'>
											<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1">
												<circle cx="12" cy="12" r="10"></circle>
												<line x1="12" y1="8" x2="12" y2="12"></line>
												<line x1="12" y1="16" x2="12.01" y2="16"></line>
											</svg>
											<p>Нет занятий</p>
										</div>
									{/if}
								</div>
							{/each}
						</div>
					{/each}
				</div>
			{:else}
				<div class="error-state">
					<svg width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.2">
						<circle cx="12" cy="12" r="10"></circle>
						<line x1="12" y1="8" x2="12" y2="12"></line>
						<line x1="12" y1="16" x2="12.01" y2="16"></line>
					</svg>
					<p>Расписание не найдено</p>
					<button class="retry-btn" on:click={() => onGroupSelect(selectedGroup)}>
						Повторить загрузку
					</button>
				</div>
			{/if}
		{/if}
	</div>
</div>

<style>
	:global(body) {
		margin: 0;
		font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
		background-color: #edeef0;
		color: #1c1e21;
		overflow: hidden;
	}

	.app-container {
		display: flex;
		height: 100vh;
		overflow: hidden;
	}

	/* Левая колонка - список групп (1/5 экрана) - VK стиль */
	.groups-column {
		flex: 1;
		min-width: 240px;
		max-width: 320px;
		background: white;
		border-right: 1px solid #dce1e6;
		display: flex;
		flex-direction: column;
		overflow: hidden;
	}

	.groups-header {
		padding: 16px;
		border-bottom: 1px solid #dce1e6;
		background: white;
	}

	.header-content {
		display: flex;
		align-items: center;
		gap: 10px;
		color: #2680eb;
	}

	.header-content svg {
		stroke: #2680eb;
	}

	.header-content h3 {
		margin: 0;
		font-size: 1rem;
		font-weight: 600;
		color: #1c1e21;
		text-transform: uppercase;
		letter-spacing: 0.3px;
	}

	.groups-content {
		flex: 1;
		overflow-y: auto;
		padding: 12px;
		background: #f5f7fa;
	}

	.groups-footer {
		padding: 12px 16px;
		border-top: 1px solid #dce1e6;
		background: white;
		font-size: 0.85rem;
		color: #818c99;
	}

	.total-groups {
		display: flex;
		align-items: center;
		gap: 4px;
	}

	/* Правая колонка - расписание (4/5 экрана) */
	.schedule-column {
		flex: 4;
		background: #edeef0;
		overflow-y: auto;
		padding: 20px;
		box-sizing: border-box;
	}

	/* Welcome message */
	.welcome-message {
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		height: 100%;
		text-align: center;
		color: #818c99;
		padding: 20px;
		background: white;
		border-radius: 16px;
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
	}

	.welcome-message svg {
		stroke: #2680eb;
		margin-bottom: 20px;
		opacity: 0.8;
	}

	.welcome-message h2 {
		font-size: 1.8rem;
		margin-bottom: 12px;
		color: #1c1e21;
		font-weight: 600;
	}

	.welcome-message p {
		font-size: 1rem;
		color: #818c99;
	}

	/* Schedule header */
	.schedule-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 20px;
		padding: 16px 20px;
		background: white;
		border-radius: 16px;
		box-shadow: 0 2px 8px rgba(255, 0, 0, 0.06);
	}

	.header-left {
		display: flex;
		align-items: center;
		gap: 12px;
		flex-wrap: wrap;
	}

	.header-left h2 {
		margin: 0;
		color: #1c1e21;
		font-size: 1.3rem;
		font-weight: 600;
	}

	.form-badge {
		background: #2680eb;
		color: white;
		padding: 4px 12px;
		border-radius: 20px;
		font-size: 0.8rem;
		font-weight: 500;
	}

	.header-right {
		color: #818c99;
		font-size: 0.85rem;
	}

	.last-update {
		display: flex;
		align-items: center;
		gap: 6px;
	}

	/* Schedule Info */
	.schedule-info {
		padding-right: 8px;
	}



	/* Улучшенные стили для расписания - больше цвета и визуальных элементов */
	.month-section {
		background: white;
		border-radius: 16px;
		margin-bottom: 20px;
		overflow: hidden;
		box-shadow: 0 2px 12px rgba(0, 0, 0, 0.08);
		transition: transform 0.2s, box-shadow 0.2s;
	}

	.month-section:hover {
		box-shadow: 0 4px 16px rgba(0, 0, 0, 0.12);
	}

	.month-header {
		background: linear-gradient(135deg, #2680eb 0%, #1f6bc0 100%);
		padding: 16px 20px;
		display: flex;
		justify-content: space-between;
		align-items: center;
		border-bottom: none;
	}

	.month-title {
		margin: 0;
		font-size: 1.2rem;
		font-weight: 600;
		color: white;
		text-shadow: 0 1px 2px rgba(0, 0, 0, 0.1);
		letter-spacing: 0.3px;
	}

	.month-stats {
		display: flex;
		gap: 20px;
	}

	.stats-item {
		display: flex;
		align-items: center;
		gap: 6px;
		font-size: 0.9rem;
		color: white;
		font-weight: 500;
		background: rgba(255, 255, 255, 0.15);
		padding: 4px 12px;
		border-radius: 20px;
		backdrop-filter: blur(4px);
	}

	.stats-item svg {
		stroke: white;
	}

	/* Дни недели с цветовыми акцентами */
	.day-section {
		border-bottom: 1px solid #ffffff;
		transition: background-color 0.2s;
	}

	.day-section:hover {
		background-color: #ffffff;
	}

	.day-header {
		padding: 16px 20px;
		display: flex;
		justify-content: space-between;
		align-items: center;
		background: #dbedff;
		border-bottom: 1px solid #e7e8ec;
		position: relative;
	}

	.day-header::before {
		content: '';
		position: absolute;
		left: 0;
		top: 0;
		bottom: 0;
		width: 4px;
		background: linear-gradient(to bottom, #2680eb, #6ba5ff);
		opacity: 0;
		transition: opacity 0.2s;
	}

	.day-section:hover .day-header::before {
		opacity: 1;
	}

	.day-info {
		display: flex;
		align-items: center;
		gap: 12px;
	}

	.date {
		font-weight: 700;
		color: #1c1e21;
		font-size: 1.1rem;
		background: #f0f2f5;
		padding: 4px 12px;
		border-radius: 20px;
	}

	.day-week {
		color: #2680eb;
		font-size: 0.95rem;
		font-weight: 500;
		text-transform: uppercase;
		letter-spacing: 0.5px;
	}

	.today-badge {
		background: #ff3347;
		color: white;
		padding: 4px 12px;
		border-radius: 20px;
		font-size: 0.8rem;
		font-weight: 600;
		letter-spacing: 0.3px;
		box-shadow: 0 2px 8px rgba(255, 51, 71, 0.3);
	}

	/* Занятия с улучшенным дизайном */
	.lessons {
		padding: 16px;
		background: #fafbfc;
	}

	.lesson {
		display: flex;
		gap: 16px;
		padding: 16px;
		background: white;
		border: 1px solid #e7e8ec;
		border-radius: 14px;
		margin-bottom: 12px;
		transition: all 0.2s;
		position: relative;
		overflow: hidden;
	}

	.lesson::before {
		content: '';
		position: absolute;
		left: 0;
		top: 0;
		bottom: 0;
		width: 4px;
		background: #2680eb;
		opacity: 0.3;
	}

	.lesson:hover {
		border-color: #2680eb;
		box-shadow: 0 4px 16px rgba(38, 128, 235, 0.15);
		transform: translateY(-2px);
	}

	.lesson:hover::before {
		opacity: 1;
	}

	.lesson-time {
		flex: 0 0 100px;
		font-weight: 600;
		color: #2680eb;
		font-size: 0.95rem;
		line-height: 1.4;
		padding-left: 8px;
	}

	.time-end {
		color: #818c99;
		font-size: 0.85rem;
		font-weight: 400;
		display: block;
		margin-top: 2px;
	}

	.lesson-content {
		flex: 1;
	}

	.subject {
		font-weight: 700;
		color: #1c1e21;
		margin-bottom: 10px;
		font-size: 1.05rem;
		line-height: 1.3;
	}

	.lesson-details {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 10px;
	}

	.lesson-type {
		padding: 4px 14px;
		border-radius: 20px;
		color: white;
		font-size: 0.8rem;
		font-weight: 600;
		text-transform: uppercase;
		letter-spacing: 0.3px;
		box-shadow: 0 2px 6px rgba(0, 0, 0, 0.1);
	}

	/* Разные цвета для разных типов занятий */
	.lesson-type[data-type="Лекция"] {
		background: linear-gradient(135deg, #2680eb, #4a9eff);
	}

	.lesson-type[data-type="Практика"] {
		background: linear-gradient(135deg, #11a76a, #1ed685);
	}

	.lesson-type[data-type="Лабораторная"] {
		background: linear-gradient(135deg, #e64646, #ff6b6b);
	}

	.lesson-type[data-type="Семинар"] {
		background: linear-gradient(135deg, #a885d9, #c4a3ff);
	}

	.teacher {
		display: flex;
		align-items: center;
		gap: 6px;
		color: #e64646;
		background: #fee9e9;
		padding: 4px 14px;
		border-radius: 20px;
		font-size: 0.85rem;
		font-weight: 500;
	}

	.teacher svg {
		stroke: #e64646;
	}

	.audience {
		display: flex;
		align-items: center;
		gap: 6px;
		color: #11a76a;
		background: #e2f4e9;
		padding: 4px 14px;
		border-radius: 20px;
		font-size: 0.85rem;
		font-weight: 500;
	}

	.audience svg {
		stroke: #11a76a;
	}

	/* Стиль для сегодняшнего дня */
	.day-section.today {
		background: #f0f7ff;
		border-left: 4px solid #2680eb;
		margin-left: -4px;
	}

	.day-section.today .day-header {
		background: #9ecbff;
	}

	.day-section.today .date {
		background: #2680eb;
		color: white;
	}

	/* Пустые дни с иконкой */
	.no-lessons {
		padding: 32px;
		text-align: center;
		color: #818c99;
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 12px;
		background: #fafbfc;
		border-radius: 12px;
		margin: 8px;
	}

	.no-lessons svg {
		stroke: #2680eb;
		opacity: 0.5;
		width: 32px;
		height: 32px;
	}

	.no-lessons p {
		font-size: 0.95rem;
		font-weight: 500;
		color: #818c99;
	}

	/* Анимации */
	@keyframes fadeIn {
		from {
			opacity: 0;
			transform: translateY(10px);
		}
		to {
			opacity: 1;
			transform: translateY(0);
		}
	}

	.month-section {
		animation: fadeIn 0.3s ease;
	}

	/* Мобильные стили */
	@media (max-width: 768px) {
		.month-header {
			flex-direction: column;
			align-items: flex-start;
			gap: 12px;
			padding: 14px 16px;
		}

		.month-stats {
			width: 100%;
			justify-content: space-between;
		}

		.stats-item {
			font-size: 0.8rem;
			padding: 4px 10px;
		}

		.day-header {
			flex-direction: column;
			align-items: flex-start;
			gap: 10px;
			padding: 14px 16px;
		}

		.day-info {
			width: 100%;
			justify-content: space-between;
		}

		.date {
			font-size: 1rem;
			padding: 4px 10px;
		}

		.lesson {
			flex-direction: column;
			gap: 10px;
			padding: 14px;
		}

		.lesson-time {
			flex: none;
			width: 100%;
			padding-left: 0;
			padding-bottom: 8px;
			border-bottom: 1px dashed #e7e8ec;
			font-size: 0.9rem;
		}

		.lesson-details {
			flex-direction: column;
			align-items: stretch;
			gap: 6px;
		}

		.lesson-type, .teacher, .audience {
			width: 100%;
			text-align: center;
			justify-content: center;
			padding: 6px 12px;
		}

		.subject {
			font-size: 1rem;
			margin-bottom: 8px;
		}
	}

	/* Для совсем маленьких экранов */
	@media (max-width: 480px) {
		.month-title {
			font-size: 1rem;
		}

		.stats-item {
			font-size: 0.75rem;
			padding: 3px 8px;
		}

		.date {
			font-size: 0.9rem;
		}

		.day-week {
			font-size: 0.8rem;
		}

		.lesson-time {
			font-size: 0.85rem;
		}

		.subject {
			font-size: 0.95rem;
		}
	}
</style>